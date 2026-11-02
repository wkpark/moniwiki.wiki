# Wiki 로그

## [2026-11-02] 문서 갱신 | ACL TTL 의도와 PR #208 후속 수정

- 출처: PR #208 커밋 `4c0c1f4`, 유지보수자 설명(TTL 잠금은 트롤링 대응용 단계적 조치)
- 분류: 현재 시스템 / 현재 분석
- 수정: [[MoniWiki ACL Design]], [[MoniWiki ACL Design-en]]
- 메모: TTL의 의도를 기록하고, 같은 주체에서 나중 만료 시각이 이기는 동작을 의도된 동작으로 바꿨다. 설계 문제마다 상태(PR #208에서 수정, 일부 완화, 후속 과제)를 붙였다.

## [2026-11-02] 소스 리뷰 | ACL 보안 플러그인 설계

- 출처: `plugin/security/acl.php`, `plugin/aclinfo.php`, `wiki.php`, `wikilib.php`, `config/acl.default.php.sample`, PR #208
- 분류: 현재 시스템 / 현재 분석
- 생성: [[MoniWiki ACL Design]], [[MoniWiki ACL Design-en]]
- 수정: [[Home]]
- 메모: master `0611d32` 기준으로 ACL 파일 문법, 캐시, 판정 순서와 우선순위, 동적 ACL과 aclinfo를 정리했다. PR #208과의 차이와 소스 추적으로 찾은 설계 문제 8가지를 함께 기록했다.

## [2026-08-08] 소스 리뷰 | `wiki.php` 요청 런타임

- 출처: `wiki.php`, `wikilib.php`, `plugin/UploadFile.php`
- 분류: 현재 시스템 / 현재 분석
- 생성: [[MoniWiki System Overview]], [[Wiki Request Runtime]], [[Wiki Security Review Notes]]
- 수정: [[Home]]
- 메모: bootstrap, 요청 parsing, session/auth 순서, action dispatch, 중앙 요청 identity 경계를 문서화했다.

## [2026-08-08] 문서 정리 | 한글 기본 문서와 영문 분리

- 출처: 기존 wiki 문서
- 분류: 현재 시스템 / 문서 정리
- 생성: [[MoniWiki System Overview-en]], [[Wiki Request Runtime-en]], [[Wiki Security Review Notes-en]], [[Wiki Log-en]]
- 수정: [[Home]], [[MoniWiki System Overview]], [[Wiki Request Runtime]], [[Wiki Security Review Notes]], [[Wiki Log]]
- 메모: 기본 문서는 한글 본문으로 유지하고, 영문 원문은 `-en.md` 문서로 분리했다.
