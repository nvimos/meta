---
id: TASK-431
title: 'merge_beside.dart in parts by concern'
status: In Progress
assignee: []
created_date: '2026-12-22'
labels:
  - ops
  - maintainability
dependencies: []
ordinal: 431000
priority: medium
---

## Description

Change: `ops-recent-work-cleanup`.

`lib/local/merge_beside.dart` has 1,058 lines and one class with about 50 methods. Split it with
`part` files, as `workspace.dart` was; callers and behaviour stay.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 no part is over 400 lines
- [x] #2 no method body changed (only moved)
- [ ] #3 the merge tests pass and `make analyze` is clean
- [x] #4 the file budget list in the Ops `CLAUDE.md` has the current sizes
<!-- AC:END -->

## Notes

- 2026-12-22: Ops `90ff756`: 153 lines and six parts of at most 201; a script showed that no line was lost or changed.
  Reviewed through OpenCode (beam-contributor): ok. `local_merge_test`, `merge_write_test` and the losing_* files pass.
