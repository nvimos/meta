# Tasks

## 1. Build

- [ ] 1.1 unquote a git path in both parsers (`lib/local/diff_parse.dart`, relay
  `lua/nvimos/diffparse.lua`): quoted `a/` and `b/`, octal escapes, rename headers; hunks keep that
  path; `---` / `+++` lines use the same reading and do not wipe a path already taken from the header
- [ ] 1.2 quote a path in `LocalBackend._hunkPatch` the way git does, and only when it needs quoting;
  stage, unstage and discard hunk go through that patch
- [ ] 1.3 if the relay builds its own hunk patch instead of reusing the raw header, quote there too

## 2. Acceptance

No hands-on checks. The user asked not to try these in the app. These are the checks that pass or
fail the change.

- [ ] 2.1 a quoted header with a space parses to the real path, in both parsers
- [ ] 2.2 a quoted header with an octal escape parses to the real path
- [ ] 2.3 an unquoted header still parses as it does today
- [ ] 2.4 a hunk patch for a path with a space is quoted, and `git apply` accepts it in a temp repo
- [ ] 2.5 a hunk patch for `lib/cart.dart` is unquoted, as today
