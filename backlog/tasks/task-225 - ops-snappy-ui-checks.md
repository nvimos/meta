---
id: TASK-225
title: 'ops snappy UI checks: responsiveness tests that fail past a budget'
status: In Progress
assignee: []
created_date: '2026-11-28'
labels:
  - project:ops
  - performance
  - tests
dependencies: []
ordinal: 225000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

ops: moving through the Tasks list took 150-380 ms per key in a widget test on `nvimos-meta` (192 tasks); the app's log had a click-to-frame p95 of 615 ms. A debugging session found per-read parsing in the model and the whole view rebuilding on a selection. Make responsiveness a maintained check: a fixture snapshot of real planning data and tests per Tasks view and interaction that fail past a budget.

Change: `openspec/changes/ops-snappy-ui-checks/`

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 a checked-in fixture of a real project's planning data, unpacked into a temp repo per test and cleaned up
- [x] #2 structural budgets (rebuilds, mounts, expensive calls, derived data kept) gate `make test` for the Tasks views: Inbox, Open tasks, To Do, In Progress, Needs Test, Done, Dropped, All tasks, Changes, Milestones
- [x] #3 timings per view and interaction are printed, with generous thresholds that fail on a large regression
- [x] #4 `make snappy-app` measures frame timings in the real app in profile mode
- [x] #5 a cursor move rebuilds only the list rows and the detail panel
<!-- AC:END -->

## Notes

- 2026-11-30: 2.1 done (ops `976568f`): the old checks passed with per-read getters put back, so a check
  was added that fails on them. 2.2: two green runs of the 17 covering files, not of the whole
  `make test`, so the box stays open. 2.5 is hands-on.
- 2026-12-14: 2.2 rechecked at ops `4cbf53a`: the 17 covering files twice green (+51 ~1 each); full
  `make test test_concurrency=2` green (+1299 ~1, 23:22). Default 4-file runs hit unrelated git
  timeout flakes (`data_loss_test`, `nvim_remote_test` and others); each passed at `--concurrency=1`.
  `remote_branches_test` needs `GIT_SSH` unset in this shell. 2.5 left for the human.
