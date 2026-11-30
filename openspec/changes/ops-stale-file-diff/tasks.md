# Tasks

## 1. Build

- [ ] 1.1 in `ChangesState._reconcile`, capture the path and the side before the `diffFile` await,
  and write `diff` only when that path and side are still selected and `gen` still matches
- [ ] 1.2 a click during that await does not need to bump `_gen`; the path check is what drops the
  stale answer

## 2. Acceptance

No hands-on checks. The user asked not to try these in the app.

- [ ] 2.1 a test completes a cart `diffFile` after `select` has moved to tax, and the stored diff is
  not cart's
- [ ] 2.2 a reconcile that finishes for the file still selected still stores that diff
- [ ] 2.3 a newer reconcile (`gen` moved on) still drops the older answer
