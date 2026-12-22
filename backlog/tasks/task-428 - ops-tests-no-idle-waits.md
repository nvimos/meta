---
id: TASK-428
title: 'tests: no wait for nothing, cheaper fixtures'
status: To Do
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
- [ ] #1 no `pumpUntil` on a condition that cannot come true
- [ ] #2 `merge_view_trials_test` builds its fixtures side by side, with fewer Git processes
- [ ] #3 `history_resize_timing_test` keeps its checks and draws fewer frames
- [ ] #4 the same cases pass; times before and after are in the notes
<!-- AC:END -->
