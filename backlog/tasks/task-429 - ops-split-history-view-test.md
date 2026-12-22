---
id: TASK-429
title: 'tests: split history_view_test by subject'
status: Needs Test
assignee: []
created_date: '2026-12-22'
labels:
  - ops
  - maintainability
dependencies: []
ordinal: 429000
priority: medium
---

## Description

Change: `ops-recent-work-cleanup`.

`test/history_view_test.dart` has 1,794 lines and runs 79 s on one worker.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 the fake backend and the mount helper are in `test/support/`
- [x] #2 no History view test file is over 700 lines
- [x] #3 the number of cases is the same before and after, and all pass
<!-- AC:END -->

## Notes

- 2026-12-22: Ops `b1d327d`: four files of at most 532 lines over `test/support/history.dart`, 75 cases before and after, all pass.
