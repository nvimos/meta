---
id: TASK-409
title: 'ops: verify cases for Settings search, page keys and the per-project rail'
status: Needs Test
assignee: []
created_date: '2026-12-19'
labels:
  - project:ops
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 409000
---

## Description

Change: `release26-final-spring` (openspec/changes/release26-final-spring).
Source tasks (their Needs Test / Verify boxes): TASK-258, TASK-254, TASK-249.

Same method as TASK-407. Settings search has `verify-settings-search`; read it against the Verify boxes first. Page Up/Down keep the last row seen; the rail's order and hidden set are saved per project.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 each Verify box is proved by a test, a verify case, or left open with the reason
- [x] #2 new tests pass and analyze is clean
- [x] #3 new verify cases parse and are listed; real-window runs wait for the user's go-ahead
- [x] #4 source task notes carry the evidence; status unchanged
<!-- AC:END -->

## Notes

- 2026-12-19 (run 20261219T121849Z, branch `PR-verify-remote-branches`, commit `1516e7c`): updated `tool/interactive/cases/verify-settings-search.ps1`; verified 8/8 in `results/verify/verify-remote-branches/report-13.md` (clicking the PDF row in results writes `flags.previewPdf`; `remote` finds the two remote-branch settings; no-match cleared restores tabs). TASK-258 Verify 5/5 ticked. TASK-254's four Verify boxes were already checked 2026-12-09; `test/page_step_test.dart` 5 passed. TASK-249 is Done with its three Verify boxes already checked; `test/rail_per_project_test.dart` 5 passed. `test/settings_test.dart` 12 passed. `make analyze` clean; `%TEMP%/nvimos_*` count 12 before and after.
