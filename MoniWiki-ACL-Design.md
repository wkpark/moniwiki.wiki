# MoniWiki ACL 설계

이 문서는 현재 소스코드 기준으로 ACL 보안 플러그인(`plugin/security/acl.php`의 `Security_ACL`)과 동적 ACL 관리 플러그인(`plugin/aclinfo.php`)의 설계를 정리한다. 기준은 master `0611d32`(1.3.0-rc1)이다. 리뷰 중인 [PR #208](https://github.com/wkpark/moniwiki/pull/208)이 바꾸는 부분은 따로 표시한다.

## 한눈에 보기

ACL은 "누가(주체) / 어느 페이지에서 / 어떤 action을" 할 수 있는지를 `allow`, `deny`, `protect` 세 가지 type으로 정한다. 주체는 사용자 ID나 `@그룹`이다.

- 요청마다 `wiki.php`가 `is_allowed()`로 action 실행 여부를 판정한다.
- POST 요청이면 `is_protected()`로 관리자 비밀번호(`admin_passwd`)를 요구할지 정한다.

```mermaid
flowchart TD
    Files["ACL 파일<br/>config/acl.default.php"] --> Read["read_acl()<br/>include, 블록 문법 전개"]
    Read --> Parse["parse_acl()"]
    Parse --> Default["settings: acl_default<br/>'*' 기본 규칙"]
    Parse --> Rules["settings: acl_rules<br/>패턴 규칙"]
    Parse --> Pages["acl 캐시<br/>페이지별 정적 ACL"]
    Parse --> Groups["settings: acl_group<br/>그룹 정의"]
    AclInfo["aclinfo 플러그인<br/>운영진이 추가"] --> Aux["aux_acl 캐시<br/>페이지별 동적 ACL + TTL"]
    Default --> GetAcl["get_acl(page, id)"]
    Rules --> GetAcl
    Pages --> GetAcl
    Aux --> GetAcl
    Groups --> GetAcl
    GetAcl --> Check["acl_check()"]
    Check --> Allowed["is_allowed()"]
    Check --> Protected["is_protected()"]
```

## 활성화와 설정

| 설정 | 역할 |
| --- | --- |
| `$security_class = 'acl'` | ACL 플러그인을 쓴다. |
| `$acl_type` | `config/acl.<type>.php`를 읽는다. 없으면 `acl.default.php`를 읽는다. |
| `$owners`, `$wikimasters` | ACL 판정을 건너뛰는 사용자(`allowed_users`)다. |
| `$members`, `$acl_admin_groups` | `is_member`인 운영진이다. aclinfo로 동적 ACL을 바꿀 수 있다. |
| `$admin_passwd` | 보호 대상 POST action에 요구하는 비밀번호다. |
| `$acl_specialpages` | `User:%ID%`처럼 사용자별로 정해지는 특수 페이지다. |
| `$aclinfo_actions` | aclinfo에서 다룰 수 있는 action 목록이다. 기본값은 `savepage`, `deletepage`, `info`, `diff`, `recall`, `revert`다. |
| `$aclinfo_member_group` | aclinfo simple 모드의 "Member User" 체크박스가 가리키는 그룹이다. |
| `$acl_debug` | 판정 과정(주체 목록, allow/deny 결과)을 출력한다. |
| `$control_read`, `$check_editable` | show 경로의 read 검사, edit 아이콘 잠금 표시다. |

ACL 파일 위치는 `$DBInfo->config_dir`이고, 지정하지 않으면 `config/`다. ACL 파일을 읽을 수 없으면 기본 규칙이 `* @ALL allow *`로 잡힌다. 하지만 이때 페이지 ACL 캐시 객체가 만들어지지 않아서 `get_acl()`에서 fatal error가 난다(아래 설계 문제 8).

## ACL 파일 문법

### 규칙 줄

```
# 페이지|패턴   주체      type      action 목록
*               @ALL      deny      *
*               @ALL      allow     read,edit,savepage
*               @User     allow     *
HelpOn*         @User     deny      edit,uploadfile,diff
MoniWiki        @ALL      deny      edit,uploadfile,diff
*               @ALL      protect   deletepage,rename
```

- 첫 칸은 페이지 이름, 패턴, 또는 `*`(모든 페이지에 적용되는 기본 규칙)다. 쉼표로 여러 개를 쓸 수 있다.
- 둘째 칸은 주체 하나다. `@그룹` 또는 사용자 ID를 쓴다.
- type은 `allow`, `deny`, `protect` 중 하나다.
- action은 쉼표로 구분한 목록이다. `*`는 모든 action이고, 비워 두면 `*`로 처리한다.
- `#` 뒤는 주석이다.

첫 칸이 `^`로 시작하거나, `$`로 끝나거나, `*`를 포함하면 정규식 패턴으로 본다. 변환 규칙은 다음과 같다.

- `*`(또는 `.*`)는 `.*`가 된다.
- 이스케이프하지 않은 `/`는 `\/`가 된다.
- 앞뒤에 `^`, `$`를 붙인다.

예를 들어 `HelpOn*`은 `^HelpOn.*$`, `MoniWiki/*`는 `^MoniWiki\/.*$`가 된다. 패턴이 아니면 정확한 페이지 이름으로 본다.

### 그룹 정의

```
@Staff    Alice,Bob        10
@Guest    Anonymous
@Office   192.168.0.0/24
```

- 형식은 `@이름  구성원목록  [우선순위]`다. 우선순위를 생략하면 2다.
- 구성원은 사용자 ID다. IPv4/IPv6 주소나 CIDR 구성원은 익명 사용자에게만 적용된다.
- master는 구성원 목록을 정규식으로 매칭한다. PR #208은 문자 그대로 비교한다.

사용자 프로필의 `groups` 필드나 외부 인증 플러그인이 채운 그룹도 주체 목록에 들어간다.

### include와 블록 문법

- `AccessFile <path>` 또는 `IncludeFile <path>`로 다른 ACL 파일을 포함한다. 상대 경로는 현재 파일 기준이다.
- 블록 문법은 `read_acl()`이 일반 규칙 줄로 펼친다.

```
AccessGroup  @Guest
AccessRule   deny   *
AccessRule   allow  read
AccessList   SecretPage,PrivatePage
```

`AccessGroup`으로 주체를 정하고 `AccessRule`로 type과 action을 모은다. 그다음 `AccessList`(또는 목록 파일을 읽는 `AccessListFile`)의 각 페이지에 대해 규칙 줄을 만든다.

## 파싱 결과와 캐시

| Cache_text arena | 키 | 내용 |
| --- | --- | --- |
| `settings` | `acl` | include를 펼친 전체 줄. ACL 파일들을 deps로 저장하므로, 파일이 바뀌면 다음 요청에서 다시 파싱한다. |
| `settings` | `acl_group` | 그룹 정의 줄 |
| `settings` | `acl_default` | `*` 기본 규칙 |
| `settings` | `acl_rules` (master), `acl_rules_v2` (PR #208) | 패턴 규칙 |
| `acl` | 페이지 이름 | 정확한 페이지 이름에 대한 정적 ACL |
| `aux_acl` | 페이지 이름 | aclinfo로 추가한 동적 ACL |

내부 ACL 데이터는 주체를 키로 하고, type별 action 목록을 값으로 갖는다.

```php
array(
  '@ALL'  => array('deny' => array('edit', 'diff'), 'allow' => array('read')),
  'Alice' => array('allow' => array('*')),
)
```

같은 페이지와 주체에 대한 줄이 여러 개면 `merge_acl()`이 type별 action 목록을 합친다. `deny *` 뒤에 `deny a`가 오면 `allow` 목록에서 `a`를 빼는 특수 처리가 있다(`allow *`도 대칭). 동적 ACL은 주체 항목에 `ttl`, `mtime`, `.editor` 메타데이터가 붙는다.

## 판정 과정

### 1. 주체 목록

`get_acl()`은 현재 사용자가 속한 주체 목록을 다음 순서로 만든다.

1. 로그인 사용자면 `@User`
2. 익명 사용자면 IP 주소가 맞는 그룹
3. 그룹 정의 줄에 사용자 ID가 있는 그룹
4. 사용자 프로필이나 인증 플러그인이 준 그룹
5. `@ALL`
6. `@Editor`
7. 사용자 ID 자신

`@Editor`에는 "current editor"라는 주석이 붙어 있지만, 실제로는 모든 사용자에게 붙는다.

### 2. 적용할 ACL 층 고르기

- 기본 규칙 `*`는 항상 적용한다.
- 그 위에 다음 중 **하나만** 적용한다.
  1. 정확한 페이지 ACL. 정적 ACL(`acl` 캐시)과 동적 ACL(`aux_acl` 캐시)을 합친 것이다.
  2. 1이 없으면 `acl_specialpages`에 해당하는 특수 페이지 ACL
  3. 1과 2가 없으면 ACL 파일 순서로 처음 맞는 패턴 규칙 하나

### 3. 우선순위

규칙의 우선순위는 주체 우선순위와 층 보너스를 더한 값이다.

| 주체 | 우선순위 |
| --- | --- |
| `@ALL` | 1 |
| 그룹 정의에서 우선순위를 지정한 그룹 | 지정한 값 |
| 사용자 ID | 4 |
| 그 밖의 그룹(`@User`, `@Editor`, 우선순위를 지정하지 않은 그룹) | 2 |

| 층 | 보너스 |
| --- | --- |
| 기본 규칙 `*` | 0 |
| 패턴 규칙 | 5 |
| 정확한 페이지, 특수 페이지 | 10 |

예를 들면 다음과 같다.

- `HelpOn* @User deny edit`는 2 + 5 = 7이다.
- `MoniWiki @ALL deny edit`는 1 + 10 = 11이다.
- 우선순위 100인 그룹의 기본 규칙은 100이므로 페이지 규칙보다 강하다.

### 4. allow와 deny 합치기

층(기본 규칙 다음 페이지 또는 패턴), 주체 목록, 항목 안의 type 순서대로 훑으면서 action별로 가장 높은 우선순위를 기록한다.

- 같은 action에서 allow와 deny가 부딪히면 우선순위가 높은 쪽이 남는다.
- 우선순위가 같으면 나중에 처리한 쪽이 이긴다.
- `protect`는 우선순위 없이 모은다.

master는 우선순위가 낮은 쪽이 나중에 오면 반대쪽을 지우지 않아서 둘 다 남는다. 이 때문에 와일드카드 판정이 틀어진다. 예를 들어 샘플 설정에서 `* @ALL deny *`(1)가 남아 `* @User allow *`(2)를 무력화한다. PR #208은 우선순위가 낮은 반대 항목을 버린다.

### 5. `acl_check()`

```
deny['*']가 있음   -> allow[action]이 deny['*'] 이상일 때만 허용
allow['*']가 있음  -> deny[action]이 allow['*'] 이상이면 거부, 아니면 허용
둘 다 없음         -> allow[action] >= deny[action]  (어떤 규칙도 없으면 허용)
```

explicit 모드(`$options['explicit']`)는 action 이름이 직접 나온 항목만 보고 `1`(허용), `0`(거부), `false`(언급 없음)를 돌려준다. `wiki.php`는 `name/ajax`, `name/macro` 형태의 action에 explicit 검사를 한다. 따로 정의되지 않았으면 기본 action(`name`)의 권한을 따른다.

### 6. `is_allowed()`

- action을 소문자로 바꾸고 `-`를 `/`로 바꾼다.
- 거부된 요청이 이미지 다운로드면 `default_download_image`로 바꿔서 허용한다.
- 거부된 사용자가 익명이면 `@User` 기준으로 다시 판정해서, 로그인하면 되는 경우 그렇게 안내한다.
- owners와 wikimasters는 판정을 건너뛴다. master에서는 `get_acl()`이 바로 `true`를 돌려주면서 판정 상태를 남기지 않는다. 그래서 결과가 앞선 판정 상태에 좌우되는데, 보통은 허용된다. PR #208은 `is_allowed()`가 바로 1을 돌려준다.

### 7. `is_protected()`와 관리자 비밀번호

`wiki.php`는 POST 요청에서 `is_allowed()`를 통과한 action이 `is_protected()`이면 `admin_passwd`를 요구한다. `is_protected()`는 다음 순서로 판단한다.

1. ACL의 `protect` 항목에 있으면 보호한다.
2. 아니면 `Security_base`의 기본 보호 목록(`deletepage`, `deletefile`, `rename`, `rcspurge`, `rcs`, `chmod`, `backup`, `restore`, `rcsimport`, `revert`, `userinfo`, `merge`)을 본다.
   - explicit allow가 있으면 보호하지 않는다.
   - explicit deny가 있으면 보호한다.
   - 언급이 없으면 일반 판정이 허용일 때 보호하지 않는다.

결과적으로 ACL 모드에서는 기본 보호 목록이 action이 허용되는 순간(와일드카드 허용 포함) 풀린다. 실제 비밀번호 보호는 ACL 파일의 `protect` 줄이 정한다.

owners와 wikimasters는 master에서 사실상 보호를 받지 않는다(판정 상태가 없어서). PR #208은 이들에게 기본 보호 목록을 그대로 적용한다.

### 8. 판정 캐시

`get_acl()` 결과는 `_allowed`, `_denied`, `_protected`에 저장된다.

- master는 `_acl_ok` 플래그 하나로 관리한다. 그래서 첫 판정 결과를 다른 페이지나 다른 사용자 판정에도 다시 쓴다.
- PR #208은 (page, id)가 같을 때만 다시 쓰고, `add_page_acl()`을 호출하면 무효화한다.

## 동적 ACL(aux ACL)과 aclinfo

### 사용 권한

- `?action=aclinfo` 화면에서 동적 ACL을 추가하거나 지우려면 `is_member`(운영진)여야 한다. action 자체도 ACL에서 `aclinfo`가 허용되어야 한다.
- owner가 아닌 운영진은 다음 제한을 받는다.
  - 주체는 `@ALL`, `@Guest`, `@User`만 쓸 수 있다.
  - type은 `allow`, `deny`만 쓸 수 있다(owner도 aclinfo로 `protect`는 못 쓴다).
  - action은 `aclinfo_actions` 안에서만 고를 수 있다.
- owner는 그룹 정의에 있는 그룹, 자기 그룹, Member 그룹도 지정할 수 있다.

### Simple 모드 (`[[AclInfo]]` 매크로)

체크박스는 `@ALL`, `Anonymous`(`@Guest`로 저장), `Member User`(`aclinfo_member_group`, owner만 변경 가능) 세 개다. 체크는 savepage가 허용된 상태를 뜻한다.

체크를 바꾸면 해당 주체에 `aclinfo_actions` 전체를 allow 또는 deny로 추가한다. TTL은 owner면 0(영구), 그 외에는 3600초다.

### Advanced 모드

그룹, type, action, TTL을 고른다.

- TTL 선택값이 365 이하면 일 단위(×86400초)로, 그보다 크면 초 단위로 본다.
- TTL을 고르지 않으면 0(영구)이 된다. simple 모드와 달리 owner가 아닌 운영진에게도 TTL을 강제하지 않는다.

### 저장과 병합

`add_page_acl($page, array($group => array($type => $acts, 'ttl' => ..., 'mtime' => ..., '.editor' => ...)), array('ttl' => ...))`로 저장한다.

- 기존 동적 ACL의 같은 주체에 반대 type이 있으면, 그 반대 type 목록을 통째로 지운다. 예를 들어 allow를 추가하면 기존 deny가 지워진다.
- 같은 type이면 action 목록을 합친다.
- `array($group => null)`은 그 주체를 지우고, `null`은 페이지의 동적 ACL을 모두 지운다.
- 만료 단위가 다르다.
  - master는 페이지 파일 단위(Cache_text TTL)다. TTL이 있는 파일에 영구 항목을 추가하면 남은 TTL을 물려받는다. 그래서 한 주체의 잠금이 풀릴 때 같은 페이지의 다른 주체 잠금도 함께 풀린다.
  - PR #208은 주체 항목의 `ttl`/`mtime`으로 만료를 판정하고, 파일은 TTL 0으로 저장한다. 같은 주체에 새로 쓰면 새 항목의 만료 시각이 그 주체 전체에 적용된다.
  - PR #208 이전에 저장된 legacy 파일은 파일 TTL을 그대로 존중한다. 이미 만료된 파일은 꺼진 채로 남고, 다시 쓰면 새 형식으로 바뀐다.

TTL이 있는 잠금은 트롤링을 막는 장치로 보인다. 임시로 잠그고, 트롤링이 계속되면 TTL을 늘리고, 판단이 서면 영구로 바꾼다. 따라서 같은 주체에 나중에 쓴 만료 시각이 이기는 것이 의도된 동작이다. 다만 지금 aclinfo 화면에서 고를 수 있는 주체는 그룹뿐이다(owner가 아닌 운영진은 `@ALL`, `@Guest`, `@User`). 특정 사용자를 직접 지정할 수는 없다.
- 읽을 때 `get_page_acl()`이 정적 페이지 ACL에 동적 ACL을 같은 주체 항목으로 합친다.
  - PR #208은 만료된 주체를 버린다.
  - master는 정적 ACL이 없으면 만료 검사 없이 그대로 복사한다. #207의 경고가 이 경로에서 나왔다.

### 목록 내보내기

- `?action=aclinfo&get=1`은 모든 페이지의 동적 ACL을 `page<TAB>group<TAB>type<TAB>actions[<TAB>남은 TTL]` 형식의 텍스트로 출력한다.
- owner는 `get=2`로 정적 페이지 ACL도 출력할 수 있다.
- `get=1`은 운영진 검사보다 먼저 처리되므로, `aclinfo` action이 허용된 사용자면 누구나 볼 수 있다. 샘플 설정에서는 익명 사용자도 포함된다.

## master와 PR #208 차이

| 항목 | master | PR #208 |
| --- | --- | --- |
| 동적 ACL 메타데이터(`ttl`, `mtime`, `.editor`) | 정적 ACL이 없는 페이지에서 action으로 처리돼 경고(#207) | `allow`/`deny`/`protect`만 처리 |
| 패턴 규칙 선택 | 결합 정규식 + 캡처 인덱스. 패턴에 괄호가 있거나 `*` 줄이 처음이 아니면 엉뚱한 규칙 적용 | 순서대로 직접 매칭 |
| 그룹 구성원 매칭 | 정규식 | 문자 그대로 |
| 우선순위가 낮은 반대 권한 | 남아서 와일드카드 판정을 뒤집음 | 버림 |
| 판정 캐시 | 요청당 한 번 계산하고 재사용 | (page, id)별로 계산, 변경 시 무효화 |
| 동적 ACL 만료 | 페이지 파일 단위 | 주체 단위(같은 주체는 나중에 쓴 값). legacy 파일은 파일 TTL 존중 |
| owner/wikimaster 비밀번호 보호 | 사실상 없음 | 기본 보호 목록 적용 |
| `merge_acl()`의 `*` 처리 | 반대쪽 목록이 없으면 PHP 8 TypeError | 수정 |
| 샘플 `protect` 줄 | `merge` 없음 | `merge` 포함 |

## 알려진 설계 문제

다음은 이 문서를 쓰면서 소스를 따라가 확인한 문제다. 각 제목에 처리 상태를 붙였다. PR #208에서 고친 항목은 테스트로 확인했고, 나머지는 실행 테스트로 확인하지 않았다.

### 1. (후속 과제) 정확한 페이지 ACL이 있으면 패턴 규칙이 통째로 빠진다 (master, PR #208 공통)

```
*        @ALL   allow  *
Secret*  @ALL   deny   read
```

운영진이 aclinfo로 `SecretPlan`에 `@ALL deny savepage`를 1시간 걸었다고 하자. `SecretPlan`에 정확한 페이지 ACL이 생기므로 `Secret*` 패턴이 빠지고, 그 1시간 동안 누구나 `SecretPlan`을 읽을 수 있다. 정적 ACL에 `SecretPlan` 줄을 따로 쓰면 영구히 같은 일이 생긴다. 패턴끼리도 처음 맞는 하나만 적용된다.

2015년 `36aded45`에서 캐시 기반 `get_acl()`을 도입하면서 층을 하나만 고르게 바뀌었다. 이전 평가기인 `get_acl_raw()`(지금은 호출되지 않음)는 기본 규칙, 패턴, 정확한 페이지 줄을 모두 누적하고 보너스 0/5/10으로 우선순위를 나눴다.

**해결 방향:** 정확한 페이지 ACL이 있어도 맞는 패턴 층을 같이 넣으면 된다. 우선순위 보너스가 이미 정확한 페이지가 이기도록 설계되어 있어서 변경이 작다. 맞는 패턴을 모두 누적할지는 정해야 한다. 판정이 바뀌므로 릴리스 노트가 필요하다.

### 2. (후속 과제) 정적 ACL과 동적 ACL이 같은 주체 항목으로 섞여, 어느 쪽이 이길지 키 순서에 좌우된다 (공통)

정적 ACL이 `Page @ALL deny savepage`와 `Page @ALL allow diff`인 페이지에, 운영진이 `@ALL deny diff`를 추가한다고 하자.

- 합친 항목은 `deny: [savepage, diff], allow: [diff]`가 된다.
- 둘 다 우선순위 11이고 allow를 나중에 처리하므로 diff는 계속 허용된다.
- 그런데 aclinfo 화면에는 deny diff가 보인다.

반대로 정적 `Page @ALL deny savepage`만 있는 페이지에 운영진이 `@ALL allow savepage`를 추가하면 allow가 이긴다. 즉 운영진이 owner의 정적 제한을 풀 수 있다.

**해결 방향:** 동적 ACL을 정적 ACL과 합치지 말고 별도 층으로 두고, 보너스로 우선관계를 명시하면 된다. 예를 들어 "동적 ACL이 항상 위" 또는 "항상 아래"로 정한다. 변경은 작지만 어느 쪽으로 할지는 정책 결정이다. aclinfo 화면에서도 정적 행과 동적 행을 구분해야 한다.

### 3. (의도된 동작) 같은 주체에 나중에 쓴 만료 시각이 그 주체 전체에 적용된다

PR #208에서는 1시간짜리 `@ALL deny savepage`를 더 긴 TTL로 다시 쓰면 연장되고, 같은 주체에 영구 항목을 쓰면 영구가 된다. 영구 항목 위에 짧은 TTL을 쓰면 짧아진다. 트롤링 대응(임시 잠금 → 연장 → 영구) 흐름에 맞는 동작이라 문제로 보지 않는다. `testLatestExpirationForSameGroupWins`로 고정했다.

한 주체 안의 action들은 만료 시각을 하나로 공유한다. master의 페이지 파일 단위 만료(다른 주체까지 함께 만료되는 문제)는 PR #208에서 고쳐졌다.

### 4. (PR #208에서 수정) 업그레이드하면 만료된 legacy 동적 ACL 파일이 되살아난다

PR #208의 첫 버전은 파일 TTL을 무시하고 읽었다. 그래서 예전 코드가 만든 "파일 TTL 만료, 주체 `ttl` 0" 파일이 영구 항목으로 다시 켜졌다.

**처리:** `4c0c1f4`에서 legacy 파일의 파일 TTL을 다시 존중하도록 고쳤다. 새 형식은 파일 TTL을 항상 0으로 저장하므로 새 파일에는 영향이 없다. 이미 만료된 파일은 꺼진 채로 남고, export(`get=1`) 때 정리된다. 아직 살아 있는 파일은 다시 쓸 때 주체 단위 만료로 바뀐다.

### 5. (일부 완화) ACL 모드의 기본 비밀번호 보호는 action이 허용되면 풀린다 (공통 설계, PR #208에서 드러남)

PR #208에서는 샘플 설정의 `* @User allow *`가 실제로 적용된다. 그러면 샘플 `protect` 줄에 없는 `merge`(페이지 이력 병합)를 로그인 사용자가 비밀번호 없이 실행할 수 있다. master에서는 `@ALL deny *`가 남아 있어서 아예 거부됐다. `userinfo`도 열리지만, 플러그인 자체 검사 때문에 운영진이 아닌 사용자는 자기 자신만 다룰 수 있다.

**해결 방향:**
- (a) 샘플 `protect` 줄에 `merge`를 추가한다. `4c0c1f4`에서 반영했다. 샘플을 쓰는 새 설치에만 효과가 있으므로, 기존 사이트는 `protect` 줄을 점검해야 한다.
- (b) `is_protected()`가 와일드카드 허용으로는 기본 보호를 풀지 않게 하고, explicit allow만 보호를 풀게 한다. 기존에 `* @ALL allow *`를 쓰는 사이트에서는 비밀번호를 묻는 경우가 늘어나므로 정책 결정이 필요하다. 후속 과제다.

사용자 모듈(`userinfo`) 쪽 보안 문제도 후속 과제로 미뤘다.

### 6. (후속 과제) owners/wikimasters 정책이 정의되어 있지 않다

master는 판정 상태를 남기지 않아서 결과가 앞선 판정에 좌우되고, 보통은 허용되며 비밀번호 보호도 없다. PR #208은 허용하되 기본 보호 목록을 적용한다. 어느 쪽이 맞는지는 정책 결정이다. 후속 과제로 미뤘고, PR #208은 지금 기본 보호 목록을 적용하는 상태다.

### 7. (PR #208에서 수정) `merge_acl()`의 `*` 특수 처리에서 TypeError가 난다

정적 `SomePage @ALL deny *`(같은 주체의 allow 줄 없음)에 동적 ACL `@ALL deny savepage`가 더해지면 `array_diff(null, ...)`가 호출되어 PHP 8에서 fatal이 났다.

**처리:** `4c0c1f4`에서 반대쪽 목록이 있을 때만 `array_diff()`를 호출하도록 고쳤다.

### 8. (후속 과제) 기타

- ACL 모드인데 ACL 파일을 읽을 수 없으면, 생성자가 `$this->cache`와 `$this->aux_cache`를 만들지 않는다. 그래서 첫 판정에서 `get_page_acl()`이 null에 `fetch()`를 호출해 fatal error가 난다. 기본 규칙만으로 판정하도록 빈 캐시 처리를 넣으면 된다.
- 우선순위가 같은 allow와 deny는 나중에 처리한 쪽이 이긴다. 명시적인 규칙이 없다.
- `@Editor`는 주석과 달리 모든 사용자에게 우선순위 2로 붙는다. 의도가 불분명하다.
- 운영진이 advanced 모드에서 TTL을 고르지 않으면 영구 항목이 된다. simple 모드는 3600초를 강제하므로 정책이 일관되지 않다. 단계적 잠금 흐름에서 owner가 아닌 운영진에게 영구 잠금을 허용할지 정해야 한다.
- `get_acl_raw()`는 호출되지 않는 예전 평가기다.
