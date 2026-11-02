# MoniWiki ACL Design

This page documents, from current source code, the design of the ACL security plugin (`Security_ACL` in `plugin/security/acl.php`) and the dynamic ACL management plugin (`plugin/aclinfo.php`). The baseline is master `0611d32` (1.3.0-rc1). Changes made by [PR #208](https://github.com/wkpark/moniwiki/pull/208), which is under review, are marked separately.

## Overview

The ACL decides "who (subject) / on which page / may run which action" with three types: `allow`, `deny` and `protect`. A subject is a user ID or a `@group`.

- On every request, `wiki.php` calls `is_allowed()` to decide whether the action may run.
- For POST requests, `is_protected()` decides whether the admin password (`admin_passwd`) is required.

```mermaid
flowchart TD
    Files["ACL files<br/>config/acl.default.php"] --> Read["read_acl()<br/>includes, block syntax"]
    Read --> Parse["parse_acl()"]
    Parse --> Default["settings: acl_default<br/>'*' default rules"]
    Parse --> Rules["settings: acl_rules<br/>pattern rules"]
    Parse --> Pages["acl cache<br/>static per-page ACL"]
    Parse --> Groups["settings: acl_group<br/>group definitions"]
    AclInfo["aclinfo plugin<br/>added by staff"] --> Aux["aux_acl cache<br/>dynamic per-page ACL + TTL"]
    Default --> GetAcl["get_acl(page, id)"]
    Rules --> GetAcl
    Pages --> GetAcl
    Aux --> GetAcl
    Groups --> GetAcl
    GetAcl --> Check["acl_check()"]
    Check --> Allowed["is_allowed()"]
    Check --> Protected["is_protected()"]
```

## Activation and Settings

| Setting | Role |
| --- | --- |
| `$security_class = 'acl'` | Enables the ACL plugin. |
| `$acl_type` | Reads `config/acl.<type>.php`, falling back to `acl.default.php`. |
| `$owners`, `$wikimasters` | Users that skip ACL evaluation (`allowed_users`). |
| `$members`, `$acl_admin_groups` | Staff with `is_member`; they can change dynamic ACLs through aclinfo. |
| `$admin_passwd` | Password required for protected POST actions. |
| `$acl_specialpages` | Per-user special pages such as `User:%ID%`. |
| `$aclinfo_actions` | Actions aclinfo may manage. Default: `savepage`, `deletepage`, `info`, `diff`, `recall`, `revert`. |
| `$aclinfo_member_group` | Group behind the "Member User" checkbox in aclinfo simple mode. |
| `$acl_debug` | Prints the evaluation (subject list, allow/deny results). |
| `$control_read`, `$check_editable` | Read check on the show path; locked edit icon. |

ACL files live in `$DBInfo->config_dir`, or `config/` when it is not set. If the ACL file cannot be read, the default rule becomes `* @ALL allow *`. However, the page ACL cache objects are then never created, so `get_acl()` hits a fatal error (design issue 8 below).

## ACL File Syntax

### Rule lines

```
# page|pattern  subject   type      actions
*               @ALL      deny      *
*               @ALL      allow     read,edit,savepage
*               @User     allow     *
HelpOn*         @User     deny      edit,uploadfile,diff
MoniWiki        @ALL      deny      edit,uploadfile,diff
*               @ALL      protect   deletepage,rename
```

- The first field is a page name, a pattern, or `*` (a default rule for every page). Several can be given, separated by commas.
- The second field is a single subject: a `@group` or a user ID.
- The type is one of `allow`, `deny`, `protect`.
- Actions are comma-separated. `*` means every action; an empty list means `*`.
- Text after `#` is a comment.

The first field is treated as a regex pattern when it starts with `^`, ends with `$`, or contains `*`. It is converted as follows.

- `*` (or `.*`) becomes `.*`.
- An unescaped `/` becomes `\/`.
- `^` and `$` are added at the ends.

For example, `HelpOn*` becomes `^HelpOn.*$` and `MoniWiki/*` becomes `^MoniWiki\/.*$`. Anything else is an exact page name.

### Group definitions

```
@Staff    Alice,Bob        10
@Guest    Anonymous
@Office   192.168.0.0/24
```

- The format is `@name  members  [priority]`. The priority defaults to 2.
- Members are user IDs. IPv4/IPv6 addresses or CIDR members apply only to anonymous users.
- master matches the member list as a regex. PR #208 compares names literally.

Groups from the user profile's `groups` field or from an external auth plugin are also added to the subject list.

### Includes and block syntax

- `AccessFile <path>` or `IncludeFile <path>` includes another ACL file. Relative paths resolve against the current file.
- `read_acl()` expands the block syntax into ordinary rule lines.

```
AccessGroup  @Guest
AccessRule   deny   *
AccessRule   allow  read
AccessList   SecretPage,PrivatePage
```

`AccessGroup` sets the subject and `AccessRule` collects types and actions. Rule lines are then generated for every page in `AccessList` (or in a list file read by `AccessListFile`).

## Parse Results and Caches

| Cache_text arena | Key | Content |
| --- | --- | --- |
| `settings` | `acl` | All lines with includes expanded. The ACL files are stored as deps, so a changed file is re-parsed on the next request. |
| `settings` | `acl_group` | Group definition lines |
| `settings` | `acl_default` | `*` default rules |
| `settings` | `acl_rules` (master), `acl_rules_v2` (PR #208) | Pattern rules |
| `acl` | page name | Static ACL for an exact page name |
| `aux_acl` | page name | Dynamic ACL added through aclinfo |

Internally an ACL maps each subject to per-type action lists.

```php
array(
  '@ALL'  => array('deny' => array('edit', 'diff'), 'allow' => array('read')),
  'Alice' => array('allow' => array('*')),
)
```

When several lines target the same page and subject, `merge_acl()` merges the per-type action lists. As a special case, `deny a` after `deny *` removes `a` from the `allow` list (and symmetrically for `allow *`). Dynamic ACL subject entries also carry `ttl`, `mtime` and `.editor` metadata.

## Evaluation

### 1. Subject list

`get_acl()` builds the subjects the current user belongs to, in this order.

1. `@User` for a logged-in user
2. For an anonymous user, groups whose IP members match
3. Groups whose definition lists the user ID
4. Groups from the user profile or the auth plugin
5. `@ALL`
6. `@Editor`
7. The user ID itself

`@Editor` carries a "current editor" comment, but in practice it is added for every user.

### 2. Choosing ACL layers

- The default `*` rules always apply.
- On top of them, **exactly one** of the following applies.
  1. The exact page ACL: the static ACL (`acl` cache) merged with the dynamic ACL (`aux_acl` cache)
  2. If there is no 1, the special-page ACL from `acl_specialpages`
  3. If there is neither 1 nor 2, the first pattern rule that matches, in ACL file order

### 3. Priority

A rule's priority is the subject priority plus a layer bonus.

| Subject | Priority |
| --- | --- |
| `@ALL` | 1 |
| Group with a priority in its definition | that value |
| The user ID | 4 |
| Other groups (`@User`, `@Editor`, groups without a priority) | 2 |

| Layer | Bonus |
| --- | --- |
| Default `*` rules | 0 |
| Pattern rules | 5 |
| Exact page, special page | 10 |

For example:

- `HelpOn* @User deny edit` is 2 + 5 = 7.
- `MoniWiki @ALL deny edit` is 1 + 10 = 11.
- A default rule of a priority-100 group scores 100, which beats page rules.

### 4. Combining allow and deny

Layers are walked in order (default rules, then the page or pattern layer), then subjects, then the types inside each entry. The highest priority is recorded per action.

- When allow and deny clash on the same action, the higher priority survives.
- On a tie, the one processed later wins.
- `protect` entries are collected without priority.

In master, a lower-priority entry processed later does not remove the opposite entry, so both remain. This breaks wildcard decisions: in the shipped sample, `* @ALL deny *` (1) survives and defeats `* @User allow *` (2). PR #208 discards the lower-priority opposite entry.

### 5. `acl_check()`

```
deny['*'] set   -> allowed only if allow[action] >= deny['*']
allow['*'] set  -> denied if deny[action] >= allow['*'], otherwise allowed
neither         -> allow[action] >= deny[action]  (allowed when no rule matches)
```

Explicit mode (`$options['explicit']`) looks only at entries that name the action directly and returns `1` (allowed), `0` (denied) or `false` (not mentioned). `wiki.php` uses the explicit check for `name/ajax` and `name/macro` actions; when they are not defined separately, the base action (`name`) permission applies.

### 6. `is_allowed()`

- The action is lowercased and `-` becomes `/`.
- A denied image download is replaced with `default_download_image` and allowed.
- When an anonymous user is denied, the check is re-run as `@User` so the message can say whether logging in would help.
- owners and wikimasters skip evaluation. In master, `get_acl()` returns `true` right away without leaving any evaluation state, so the outcome depends on the previous evaluation and is usually "allowed". PR #208 returns 1 directly from `is_allowed()`.

### 7. `is_protected()` and the admin password

For POST requests, `wiki.php` requires `admin_passwd` when an action that passed `is_allowed()` is `is_protected()`. `is_protected()` decides in this order.

1. If the action is in an ACL `protect` entry, it is protected.
2. Otherwise the `Security_base` default protected list (`deletepage`, `deletefile`, `rename`, `rcspurge`, `rcs`, `chmod`, `backup`, `restore`, `rcsimport`, `revert`, `userinfo`, `merge`) is consulted.
   - An explicit allow means not protected.
   - An explicit deny means protected.
   - If not mentioned, it is not protected when the normal check allows it.

As a result, in ACL mode the default protected list is lifted as soon as the action is allowed (including by a wildcard). Password protection is effectively decided by the `protect` lines in the ACL file.

In master, owners and wikimasters are effectively never protected (there is no evaluation state). PR #208 applies the default protected list to them.

### 8. Decision cache

`get_acl()` stores its result in `_allowed`, `_denied` and `_protected`.

- master tracks this with a single `_acl_ok` flag, so the first result is reused for other pages and other users.
- PR #208 reuses it only for the same (page, id) and invalidates it in `add_page_acl()`.

## Dynamic ACL (aux ACL) and aclinfo

### Who may use it

- Adding or removing dynamic ACLs on the `?action=aclinfo` page requires `is_member` (staff). The `aclinfo` action itself must also be allowed by the ACL.
- Staff who are not owners have these limits.
  - Subjects are limited to `@ALL`, `@Guest` and `@User`.
  - Types are limited to `allow` and `deny` (owners cannot add `protect` through aclinfo either).
  - Actions must come from `aclinfo_actions`.
- Owners may also use defined groups, their own groups and the Member group.

### Simple mode (`[[AclInfo]]` macro)

There are three checkboxes: `@ALL`, `Anonymous` (stored as `@Guest`) and `Member User` (`aclinfo_member_group`, changeable only by owners). A checked box means savepage is allowed.

Changing a box adds allow or deny for the whole `aclinfo_actions` list to that subject. The TTL is 0 (permanent) for owners and 3600 seconds for everyone else.

### Advanced mode

Pick a group, type, actions and TTL.

- TTL values up to 365 are days (×86400 seconds); larger values are seconds.
- Leaving the TTL unselected gives 0 (permanent). Unlike simple mode, no TTL is enforced for staff who are not owners.

### Storage and merging

Entries are stored with `add_page_acl($page, array($group => array($type => $acts, 'ttl' => ..., 'mtime' => ..., '.editor' => ...)), array('ttl' => ...))`.

- If the stored dynamic ACL has the opposite type for the same subject, that whole opposite list is removed. For example, adding allow removes the stored deny.
- The same type merges action lists.
- `array($group => null)` removes that subject; `null` removes the page's whole dynamic ACL.
- The unit of expiration differs.
  - master expires per page file (Cache_text TTL). Adding a permanent entry to a file that has a TTL inherits the remaining TTL, so when one subject's lock expires, the other subjects' locks on that page expire with it.
  - PR #208 judges expiration by each subject entry's `ttl`/`mtime` and stores the file with TTL 0. A new write for a subject applies its expiration to that whole subject.
  - Legacy files written before PR #208 keep honoring their file TTL. Files that already expired stay inactive, and a rewrite converts them to the new format.

TTL locks appear to be an anti-trolling tool: lock temporarily, extend the TTL if the trolling continues, and make it permanent once a decision is made. A later expiration for the same subject winning is therefore the intended behavior. Note that the aclinfo page currently offers only groups as subjects (`@ALL`, `@Guest` and `@User` for staff who are not owners); a specific user cannot be chosen directly.
- On read, `get_page_acl()` merges the dynamic ACL into the static page ACL as the same subject entries.
  - PR #208 drops expired subjects.
  - master copies the dynamic ACL as-is, without expiry checks, when there is no static ACL. The #207 warnings came from this path.

### Export

- `?action=aclinfo&get=1` prints every page's dynamic ACL as `page<TAB>group<TAB>type<TAB>actions[<TAB>remaining TTL]`.
- Owners can print the static page ACLs with `get=2`.
- `get=1` is handled before the staff check, so anyone allowed the `aclinfo` action can read it. With the sample configuration that includes anonymous users.

## master vs PR #208

| Item | master | PR #208 |
| --- | --- | --- |
| Dynamic ACL metadata (`ttl`, `mtime`, `.editor`) | Treated as actions on pages without a static ACL, causing warnings (#207) | Only `allow`/`deny`/`protect` are evaluated |
| Pattern rule selection | Combined regex + capture index; the wrong rule applies when a pattern has parentheses or the `*` line is not first | Direct matching in order |
| Group member matching | Regex | Literal |
| Lower-priority opposite permission | Kept, flipping wildcard decisions | Discarded |
| Decision cache | Computed once per request and reused | Per (page, id), invalidated on change |
| Dynamic ACL expiration | Per page file | Per subject (the later write wins for the same subject); legacy files honor their file TTL |
| Password protection for owners/wikimasters | Effectively none | Default protected list applies |
| `*` handling in `merge_acl()` | PHP 8 TypeError when the opposite list is missing | Fixed |
| Sample `protect` line | No `merge` | Includes `merge` |

## Known Design Issues

These were found by tracing the source while writing this page. Each heading carries its status. Items fixed in PR #208 are covered by tests; the others were not confirmed by running tests.

### 1. (Follow-up) An exact page ACL drops pattern rules entirely (master and PR #208)

```
*        @ALL   allow  *
Secret*  @ALL   deny   read
```

Suppose staff use aclinfo to put a one-hour `@ALL deny savepage` on `SecretPlan`. `SecretPlan` now has an exact page ACL, so the `Secret*` pattern is dropped, and for that hour anyone can read `SecretPlan`. A separate static line for `SecretPlan` does the same permanently. Among patterns, too, only the first match applies.

Selecting a single layer came in with the cached `get_acl()` in `36aded45` (2015). The earlier evaluator, `get_acl_raw()` (no longer called), accumulated default, pattern and exact-page lines and separated them by the 0/5/10 bonus.

**Fix direction:** add the matching pattern layer even when an exact page ACL exists. The bonus scheme already makes the exact page win, so the change is small. Whether to accumulate every matching pattern still needs a decision. Decisions change, so this needs a release note.

### 2. (Follow-up) Static and dynamic ACLs merge into the same subject entry, so key order decides which wins (both)

Take a page whose static ACL is `Page @ALL deny savepage` and `Page @ALL allow diff`, and suppose staff add `@ALL deny diff`.

- The merged entry is `deny: [savepage, diff], allow: [diff]`.
- Both have priority 11 and allow is processed later, so diff stays allowed.
- The aclinfo page still shows deny diff.

Conversely, adding `@ALL allow savepage` to a page whose static ACL is only `Page @ALL deny savepage` lets the allow win. In other words, staff can lift an owner's static restriction.

**Fix direction:** keep the dynamic ACL as a separate layer instead of merging it into the static ACL, and make the precedence explicit with a bonus, for example "dynamic always above" or "always below". The change is small, but which way to go is a policy decision. The aclinfo page should also distinguish static rows from dynamic rows.

### 3. (Intended) A later expiration for a subject applies to the whole subject

In PR #208, rewriting a one-hour `@ALL deny savepage` with a longer TTL extends it, and writing a permanent entry for the same subject makes it permanent. Writing a short TTL over a permanent entry shortens it. This fits the anti-trolling flow (temporary lock, extension, permanent), so it is not treated as an issue. It is pinned by `testLatestExpirationForSameGroupWins`.

Actions within one subject share a single expiration. master's per-file expiration, where other subjects expired too, is fixed by PR #208.

### 4. (Fixed in PR #208) Upgrading revived expired legacy dynamic ACL files

The first version of PR #208 read files while ignoring the file TTL. Files written by the old code with "file TTL expired, subject `ttl` 0" came back as permanent entries.

**Resolution:** `4c0c1f4` honors the file TTL of legacy files again. The new format always stores a file TTL of 0, so new files are unaffected. Files that already expired stay inactive and are cleaned up by the export (`get=1`). Files still alive switch to per-subject expiration when rewritten.

### 5. (Partly mitigated) Default password protection is lifted once an action is allowed (shared design, surfaced by PR #208)

In PR #208 the sample's `* @User allow *` actually takes effect. Logged-in users can then run `merge` (page history merge), which is not in the sample `protect` line, without a password. In master it was denied outright because `@ALL deny *` survived. `userinfo` opens too, but the plugin's own checks limit non-staff users to themselves.

**Fix direction:**
- (a) Add `merge` to the sample `protect` line. Done in `4c0c1f4`. It only affects new installs that use the sample, so existing sites should review their `protect` line.
- (b) Make `is_protected()` keep default protection under wildcard allows and lift it only for an explicit allow. Sites using `* @ALL allow *` would see more password prompts, so this needs a policy decision. Follow-up.

Security issues on the user module (`userinfo`) side are also deferred.

### 6. (Follow-up) No defined policy for owners/wikimasters

master leaves no evaluation state, so the result depends on the previous evaluation; usually allowed and unprotected. PR #208 allows them but applies the default protected list. Which is right is a policy decision. It is deferred; PR #208 currently applies the default protected list.

### 7. (Fixed in PR #208) TypeError in `merge_acl()`'s `*` special case

A static `SomePage @ALL deny *` (with no allow line for the same subject) plus a dynamic `@ALL deny savepage` called `array_diff(null, ...)`, which was fatal on PHP 8.

**Resolution:** `4c0c1f4` calls `array_diff()` only when the opposite list exists.

### 8. (Follow-up) Other

- In ACL mode, if the ACL file cannot be read, the constructor never creates `$this->cache` and `$this->aux_cache`. The first evaluation then calls `fetch()` on null in `get_page_acl()` and dies. Handling the missing caches so the default rules alone are evaluated would fix it.
- On a priority tie between allow and deny, the one processed later wins. There is no explicit rule.
- `@Editor` is added to every user at priority 2, despite its comment. Its intent is unclear.
- Staff who leave the TTL unselected in advanced mode create permanent entries, while simple mode enforces 3600 seconds. The policy is inconsistent. In the escalating-lock flow, whether staff who are not owners may set permanent locks needs a decision.
- `get_acl_raw()` is an old evaluator that is no longer called.
