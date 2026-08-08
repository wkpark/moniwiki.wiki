# Wiki Security Review Notes

This page records source-review notes for the current `wiki.php` request boundary.

## Confirmed Request Boundary Fixes

The related code branch has narrow fixes for these boundaries:

- upload filenames are checked with `_safe_filename()` before file copy;
- upload AJAX JSON values are escaped with `_json_string()`;
- redirect message link text is escaped before output;
- session startup condition no longer compares a boolean to the string `Anonymous`;
- invalid session cleanup is propagated to the main `$options` array;
- same-host checks normalize `HTTP_HOST` before comparing redirect-style URLs;
- image alignment only emits a known CSS class suffix;
- minor edit line counts are parsed without `eval()`.

These fixes remove concrete sinks while keeping the change localized to the request boundary.

## Request Identity Ordering

`wiki.php` calls `init_requests($options)` before session validation. `init_requests()` reads `MONI_ID` through `WikiUser`, loads user info, and writes `$options['id']`.

Later `_session_start()` can detect an invalid `MONIWIKI` session cookie and set `$DBInfo->user->id = 'Anonymous'`, but its `$options['id'] = 'Anonymous'` assignment is local to the function. The caller still passes the original `$options` to `wiki_main($options)`.

The current fix point is central: `_session_start()` receives `$options` by reference and invalidates both `$DBInfo->user` and the caller's `$options`. This keeps cache headers, `wiki_main()`, and plugin authorization on the same identity state.

This is preferred over patching individual plugins because authorization has already consumed `$options['id']` by the time most handlers run.

## Host Normalization Note

`_normalize_http_host()` strips a valid `:port` suffix before host comparison and cookie-domain fallback. This is intentional for proxy and localhost cases where the effective wiki host is the same but a frontend or development port is forwarded through `HTTP_HOST`.

The helper still rejects control characters, path separators, and malformed dot sequences before the normalized host is reused.

## Remaining Identity Boundary

`WikiUser::checkID()` currently rejects many punctuation characters but allows control characters. A user ID with `\r` or `\n` is accepted by `setID()`.

This is a boundary problem because user IDs flow into:

- display links such as the UserPreferences link;
- log entries;
- notification mail headers through sender/return address construction.

The low-cost fix is to reject ASCII control characters in `checkID()`. This is independent of broader password/hash modernization.

## Why Keep The Fix Central

The current code has many legacy output and plugin extension points. Fixing one raw `link_tag()` caller at a time is useful only after the main identity state is reliable.

Recommended follow-up order:

1. Tighten identity validation in `wikilib.php`.
2. Keep confirmed file and JSON boundary fixes.
3. Review high-risk actions through the now-correct central identity model.

This order is more fundamental than scattered plugin patches and still follows YAGNI: it changes the shared boundary that downstream checks already use.
