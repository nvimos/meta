---
id: TASK-407
title: 'ops: verify cases for remote branches in the picker, Changes and Pull request'
status: Needs Test
assignee: []
created_date: '2026-12-19'
labels:
  - project:ops
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 407000
---

## Description

Change: `release26-final-spring` (openspec/changes/release26-final-spring).
Source tasks (their Needs Test / Verify boxes): TASK-257, TASK-259, TASK-260, TASK-261.

Write `tool/interactive/cases/verify-*.ps1` cases (see `tool/interactive/README.md`) and widget or Neovim tests for the Verify boxes of these tasks: remote branches in the pickers, remote-checkout of a dirty tree, the Changes and Pull request views on a remote branch. Use a throwaway repo with a bare repo as the remote. Cases that open the real window are written and checked with `list_cases.ps1`, but run only with the user's go-ahead (see the prompt): mark the run box `(blocked: needs the user's go-ahead for a real-window run)`. Everything that a widget or TestNvim test can prove is proved that way and run.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 each Verify box is proved by a widget/TestNvim test, a verify case, or left open with the reason
- [x] #2 new widget and Neovim tests pass (`tool/test.ps1` with `-Flutter C:/tools/flutter/bin/flutter.bat`), analyze is clean
- [x] #3 new verify cases parse and are listed by `tool/interactive/list_cases.ps1`
- [x] #4 source task notes carry the evidence; status unchanged
<!-- AC:END -->

## Notes

- 2026-12-19 (run 20261219T120856Z, branch `PR-verify-remote-branches`, commits `76314de`, `bdf1119`): new verify cases `verify-remote-picker-sections`, `verify-remote-picker-fetch`, `verify-pr-remote-refs`, `verify-pr-remote-fast-forward` (all listed by `list_cases.ps1`), plus the `f5` key token in `tool/interactive/ahk/keys.ahk`. Real-window runs (experiment permission): `results/verify/verify-remote-branches/report-2.md` verifies the 3 existing `verify-remote-*` cases and the 2 picker cases; `report-3.md` verifies `verify-pr-remote-fast-forward`; `report-4.md` verifies `verify-remote-picker-sections`; `report-1.md` records two failures from two interactive runs overlapping on the desktop (the report names the other run pid; not app failures), superseded by report-3 and report-4. All 7 remote/PR cases have verified reports at c84632b.
- Tests run alone via `tool/test.ps1 -Flutter C:/tools/flutter/bin/flutter.bat`: `branch_picker_state_test` 14, `branch_picker_test` 21, `remote_models_test` 3, `remote_checkout_test` 12 (new per-repository Track-it end-to-end test at `bdf1119`), `pr_remote_test` 10, `nvim_remote_test` 14, `pr_state_test` 8, `local_changes_test` 3; `remote_branches_test` 16/16 with the session's `GIT_SSH` unset (with `GIT_SSH` set the existing tape test `fetch runs without a prompt...` fails because batchSsh sees GIT_SSH -> null; unrelated to this change). `make analyze`: clean (3 accepted infos). `%TEMP%/nvimos_*` count 12 before and 12 after; no stray ops.exe/flutter_tester from the runs.
- Source Verify boxes: TASK-259 3/3 proved; TASK-260 5/5 proved; TASK-261 3/3 proved; TASK-257 both left open because the Mac `m1` is gone (recorded in its notes; bare-repo and relay tests cover the mechanics). Reviewer `beam-contributor` (20261219T120856Z): fixed the end-to-end Track-it test (`bdf1119`); rejected `list-updates`/`pr-right-opens` flake claim (report-1 failures were the concurrent interactive run named in report-1; reruns report-3/4 verified); rejected commit-marks mismatch (hash line/trailers follow the away prompt for TASK-407 / release26-final-spring); leftover temp/process were another concurrent run in progress and are gone.
- 2026-12-19 (run 20261219T121849Z, branch `PR-verify-remote-branches`, commits `45963b2`, `b21d490`, `77e69af`): final clean run `results/verify/verify-remote-branches/report-8.md` (`result-b21d490-8.json`, non-dirty) verifies all 7 remote cases (`verify-remote-detached-checkout`, `verify-remote-checkout-dirty`, `verify-remote-fast-forward`, `verify-remote-picker-sections`, `verify-remote-picker-fetch`, `verify-pr-remote-refs`, `verify-pr-remote-fast-forward`). Correction to the earlier note: report-1's two failures were wrong case expectations (PR head picker has no local rows so no `upstream of main`; fast-forward case head was branched from old main so the three-dot diff did not change), not overlapping runs; fixed in `b21d490`. Own review by `subq-savant-1.4-free` (`doc-wip/away-runs/20261219T121849Z.review.subq-savant-1.4-free.md`): fixed the rebase tooltip false positive (assert the merge tooltip is gone before hovering rebase), added the 30 s timeout on the per-repo Track-it test, moved the origin/main row check inside the origin section, replaced the fixed Wait-Idle with a focus/input wait, removed the unused `$head` and fixed the expected tooltip wording. `remote_checkout_test.dart` 12/12, `pr_state_test` merge test passed, `make analyze` clean. `%TEMP%/nvimos_*` count 12 before and after; no stray ops.exe/flutter_tester from the runs.
