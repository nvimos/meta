---
id: TASK-408
title: 'ops: verify cases for remote branches in History (filter and fetch)'
status: Needs Test
assignee: []
created_date: '2026-12-19'
labels:
  - project:ops
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 408000
---

## Description

Change: `release26-final-spring` (openspec/changes/release26-final-spring).
Source tasks (their Needs Test / Verify boxes): TASK-262, TASK-263.

Same method as TASK-407, for History: the remote filter and the fetch. Use a bare repo as the remote; fetch must be proved against it.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 each Verify box is proved by a test, a verify case, or left open with the reason
- [x] #2 new tests pass and analyze is clean
- [x] #3 new verify cases parse and are listed; real-window runs wait for the user's go-ahead
- [x] #4 source task notes carry the evidence; status unchanged
<!-- AC:END -->

## Notes

- 2026-12-19 (run 20261219T121849Z, branch `PR-verify-remote-branches`, commits `b0c0def`, `3df64a1`): added `verify-history-remote-filter` and `verify-history-remote-fetch`, both listed by `list_cases.ps1`; real-window runs (experiment permission) verified in `results/verify/verify-remote-branches/report-9.md` (filter 4/4) and `report-10.md` (fetch 3/3). TASK-262 Verify 3/3 ticked; TASK-263 Verify boxes 1, 2, 4 ticked (1 by report-10 against local bare origin+m1, 2/4 by `history_autofetch_test` 13 passed + `history_active_test` 2 passed), box 3 (Mac asleep) left open because the Mac is gone (mechanism shown with missing local bare m1 in report-10). `history_refs_test` 10 passed, `history_autofetch_test` 13, `history_active_test` 2, `history_test` 14, `history_unmerged_test` 6, `make analyze` clean. `%TEMP%/nvimos_*` count 12 before and after.
