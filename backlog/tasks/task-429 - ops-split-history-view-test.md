---
id: TASK-429
title: 'tests: split history_view_test by subject'
status: To Do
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
- [ ] #1 the fake backend and the mount helper are in `test/support/`
- [ ] #2 no History view test file is over 700 lines
- [ ] #3 the number of cases is the same before and after, and all pass
<!-- AC:END -->
