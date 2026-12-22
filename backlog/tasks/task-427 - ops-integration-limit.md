---
id: TASK-427
title: 'tests: the integration tag''s limit is the only one'
status: To Do
assignee: []
created_date: '2026-12-22'
labels:
  - ops
  - maintainability
dependencies: []
ordinal: 427000
priority: medium
---

## Description

Change: `ops-recent-work-cleanup`.

Cases tagged `integration` set their own limits of 30 to 90 s, below the tag's 160 s, and time out
when Git starts slowly. One timeout fails every later case of the file.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 no case in a file tagged `integration` has a limit below the tag's
- [ ] #2 the files that timed out on 2026-12-22 pass on their own
- [ ] #3 `make analyze` clean
<!-- AC:END -->
