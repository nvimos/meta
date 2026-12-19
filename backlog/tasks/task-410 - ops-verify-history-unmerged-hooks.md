---
id: TASK-410
title: 'ops: verify cases for the History stack view, the unmerged map and hooks opt-in'
status: Needs Test
assignee: []
created_date: '2026-12-19'
labels:
  - project:ops
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 410000
---

## Description

Change: `release26-final-spring` (openspec/changes/release26-final-spring).
Source tasks (their Needs Test / Verify boxes): TASK-190, TASK-299, TASK-279.

Same method as TASK-407. `verify-history-dirty-map` exists: read it against TASK-299 first. Hooks opt-in (TASK-279): a repository's hooks run only after the user opts in; prove it with a test that makes a hook write a file.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 each Verify box is proved by a test, a verify case, or left open with the reason
- [x] #2 new tests pass and analyze is clean
- [x] #3 new verify cases parse and are listed; real-window runs wait for the user's go-ahead
- [x] #4 source task notes carry the evidence; status unchanged
<!-- AC:END -->

## Notes

- 2026-12-19 (run 20261219T121849Z, branch `PR-verify-remote-branches`, commit `3df64a1`): all Verify boxes of TASK-190 (Stack view), TASK-299 (dirty worktrees on the Unmerged map) and TASK-279 (hooks opt-in) stay open/unchecked because those features are not built. TASK-190: `plan-md/history.md` says the Stack view is not built yet, no fixture tests. TASK-299: re-ran `verify-history-dirty-map` at `3df64a1`, `results/verify/verify-remote-branches/report-14.md` could not run ("the map never listed the dirty merged branch"); `history_unmerged_test.dart` 6 passed covers branch ancestry only. TASK-279: no `hooks.json`/Settings switch/opt-in code; `git_hooks_test.dart` 5 passed covers only hooks skipped and the notice. No new tests or feature code added; `make analyze` clean; `%TEMP%/nvimos_*` count 12 before and after.
