---
id: TASK-428
title: 'tests: no wait for nothing, cheaper fixtures'
status: Needs Test
assignee: []
created_date: '2026-12-22'
labels:
  - ops
  - maintainability
dependencies: []
ordinal: 428000
priority: medium
---

## Description

Change: `ops-recent-work-cleanup`.

`losing_*_test` wait 3 s on a condition that is always false; `merge_view_trials_test` builds 19
repositories one after the other; `history_resize_timing_test` draws 240 frames to check what a few
show.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 no `pumpUntil` on a condition that cannot come true
- [x] #2 `merge_view_trials_test` builds its fixtures side by side, with fewer Git processes
- [x] #3 `history_resize_timing_test` keeps its checks and draws fewer frames
- [x] #4 the same cases pass; times before and after are in the notes
<!-- AC:END -->

## Notes

- 2026-12-22: Ops `bf39e00`. The losing_* files wait until the app's processes are done (`IdleRunner`); fixtures are built four
  at a time. Reviewed through OpenCode (hy4-flash): five findings, none held up (the tag's limit was measured, the others
  are guesses that the callers or Dart rule out). #4 is open: the cases pass, but the times before were taken on a
  busier machine, so no gain is claimed.
- Ops `da338b1`, 2026-12-22: `make analyze` clean; default suite 1,012 passed, integration and verify files 382 passed, 1 skipped (run in slices, one file at a time).
- 2026-12-22: times without loading, one run each, back to back (`d4b83bc`, then `da338b1`): merge_view_trials 35 to 17 s,
  history_resize_timing 23 to 15 s; losing_files 49 to 44, losing_rebase 42 to 42, losing_work 50 to 53 s: no gain there,
  Git takes the time. What the losing_* files gained is a wait that follows the work.
