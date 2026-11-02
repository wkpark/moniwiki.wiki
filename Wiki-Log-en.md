# Wiki Log

## [2026-11-02] doc update | ACL TTL intent and PR #208 follow-up

- Source: PR #208 commit `4c0c1f4`, maintainer note (TTL locks are an escalating anti-trolling measure)
- Tier: Current system / Current analysis
- Updated: [[MoniWiki ACL Design]], [[MoniWiki ACL Design-en]]
- Notes: Recorded the intent of TTL locks and reclassified "a later expiration wins for the same subject" as intended. Marked each design issue with its status (fixed in PR #208, partly mitigated, follow-up).

## [2026-11-02] source review | ACL security plugin design

- Source: `plugin/security/acl.php`, `plugin/aclinfo.php`, `wiki.php`, `wikilib.php`, `config/acl.default.php.sample`, PR #208
- Tier: Current system / Current analysis
- Created: [[MoniWiki ACL Design]], [[MoniWiki ACL Design-en]]
- Updated: [[Home]]
- Notes: Documented the ACL file syntax, caches, evaluation order and priorities, and dynamic ACLs with aclinfo against master `0611d32`. Recorded the differences from PR #208 and eight design issues found by tracing the source.

## [2026-08-08] source review | `wiki.php` request runtime

- Source: `wiki.php`, `wikilib.php`, `plugin/UploadFile.php`
- Tier: Current system / Current analysis
- Created: [[MoniWiki System Overview]], [[Wiki Request Runtime]], [[Wiki Security Review Notes]]
- Updated: [[Home]]
- Notes: Documented bootstrap, request parsing, session/auth ordering, action dispatch, and the central request identity boundary.
