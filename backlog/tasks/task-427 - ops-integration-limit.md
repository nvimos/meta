---
id: TASK-427
title: 'tests: the integration tag''s limit is the only one'
status: Needs Test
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
- [x] #1 no case in a file tagged `integration` has a limit below the tag's
- [x] #2 the files that timed out on 2026-12-22 pass on their own
- [x] #3 `make analyze` clean
<!-- AC:END -->

## Notes

- 2026-12-22: Ops `eb6d362`, `2650944` on `PR-release26-fixes`. Every changed file passes on a busy machine. Measured: the
  tag's 160 s also wins over a shorter `--timeout` (two 8 s cases pass under `--timeout 4s`), so CI's 45 s does not cut them.
- Ops `da338b1`, 2026-12-22: `make analyze` clean; default suite 1,012 passed, integration and verify files 382 passed, 1 skipped (run in slices, one file at a time).
