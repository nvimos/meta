# Tasks

## 1. Build

- [ ] 1.1 `Prefs.load`: a missing file is still an empty map pointed at the path that will be
  created; a file that throws or is not a JSON object is renamed to `state.json.bad-<timestamp>`
  and not used as the save target until that rename has happened
- [ ] 1.2 a notice names the aside path; the next save writes a new `state.json` and leaves the
  aside copy untouched

## 2. Acceptance

No hands-on checks. The user asked not to try these in the app.

- [ ] 2.1 a truncated `state.json` is renamed aside on load, and its bytes are unchanged after a
  later save
- [ ] 2.2 the new file after that save holds the new setting and not the old keys
- [ ] 2.3 a missing file still loads empty and is created on save, with no aside copy and no notice
- [ ] 2.4 a file that decodes to a list, not an object, is treated as broken, not as empty settings
