---
id: TASK-416
title: 'move and tag the proving tests the builders wrote'
status: Needs Test
assignee: []
created_date: '2026-12-19'
labels:
  - project:ops
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 416000
---

## Description

Change: `release26-final-spring`. Plan: `doc-wip/exec-build-2026-12-19.md` in the Ops checkout (reviewed by oc3, beam-contributor, 2026-12-19: fix first, folded in).

The away builders (jobs 3u in Ops, xa in the nvim config) started before the verify suite
existed. After their runs end (the report block lists `branches:`), move the proving tests they
wrote into the suite: Ops `test/verify/verify_task_<n>_test.dart` with `@Tags(['verify'])`; nvim
`tests/verify/test_task<n>_<topic>.lua`. Tagging is an edit, not a move: one commit per branch.
Decide per test: regression check (keep, tag verify) or one-off (add `oneoff` and the retire line).

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 every proving test of TASK-397 to 412 is in the suite, tagged or grouped, in its branch
- [ ] #2 `make test-verify` (Ops) and `make G=verify` (nvim) pass on those branches
- [ ] #3 `make test` and the default nvim run no longer include them
- [ ] #4 each one-off has its retire line and is listed in the suite's README
<!-- AC:END -->

## Notes

- 2026-12-20: bulk move done in `PR-task-416` (23 proving test files moved to `tests/verify/`, merged into `v2026`). Two mixed files (`tests/claudefterm/test_per_project.lua`, `tests/startup/test_startup.lua`) keep their new cases in the default run because splitting them into standalone verify files needs per-case setup extraction; left as-is. Tagging/retire lines still to be decided per case.
- 2026-12-19 (run 20261219T150819Z, branch `PR-verify-remote-branches`, commit `cdadcd2`, main synced in by `12577d2`): Ops half done. The branch predated TASK-414, so main was merged in first. Its only Dart proving test, "Track it for one repository only: there it tracks, another repository still detaches", moved from `test/remote_checkout_test.dart` to `test/verify/verify_task_260_test.dart` (TASK-260 is the source task whose Verify box it proves; `test/verify/README.md` says one file per source task), tagged `verify`, kept as a lasting check (no `oneoff`/retire line: it guards per-repository isolation and is its only end-to-end check). The branch's real-window cases stay in `tool/interactive/cases/` (the suite's other half, already outside `make test`). Proof: `make test-verify task=260` passed; `test/verify_dir_tags_test.dart` 2/2; `test/remote_checkout_test.dart` 11/11; `tool/test.ps1 --exclude-tags=verify test/verify/verify_task_260_test.dart` ran no tests (exit 79, "No tests match the requested tag selectors"); `make analyze` clean (3 accepted infos); `%TEMP%/nvimos_*` count 12 before and after. Review `beam-contributor` (verdict "fix first"): its branch-wide findings on the earlier run's cases were rejected - 1-2 superseded by the clean report-8 run, 3 already recorded as unproven (dirty Unmerged map not built), 4-5 optional hardening of waits in cases verified by report-8 (no window rerun), 6 the moved test proves behavior while the Git-tab widget test covers the UI and `RemoteRepo` cleans up through `keepForCleanup`, 7 intentional (a fresh fixture per run). Reasons per finding: `doc-wip/away-runs/20261219T150819Z.plan.md` in the Ops checkout. No AC is ticked: #1-#3 also name the nvim half (TASK-397..406, `make G=verify`), which is the nvim job's; status stays To Do until it lands.
- 2026-12-20: extracted the two claudefterm proving cases (scrolloff, session) into tests/verify/test_task109_*.lua and removed them from test_per_project.lua.
- 2026-12-22: the extraction of 2026-12-20 (nvim `18cc08b`) was broken: `test_task109_claude_session.lua` did not load and
  both task109 files lacked a helper, so `make G=verify` hung. Repaired on `PR-release26-integration` (`bedad2b`), which
  also makes a file that does not load fail the run. Then 103 cases ran: 102 passed. The one left, `EnableLang python ...
  -off stops it`, passes on some runs and fails on others on a busy machine: the server is asked to stop and has 30 s.
- 2026-12-22, later: `EnableLang python` passed in the `make gather` run as well.
