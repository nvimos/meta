---
id: TASK-412
title: 'ops: full suite and analyze before release'
status: Needs Test
assignee: []
created_date: '2026-12-19'
labels:
  - project:ops
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 412000
---

## Description

Change: `release26-final-spring` (openspec/changes/release26-final-spring).
Source tasks (their Needs Test / Verify boxes): none (release gate).

Run `make analyze` and the full suite once, with timeouts (25 minutes at most; one file at a time with `tool/test.ps1` if the full run is too slow). Rerun any failing file alone before calling it a regression (see CLAUDE.md, Running tests). Check the count of `nvimos_*` folders in %TEMP% before and after. Fix real regressions in a lane worktree; record flaky ones.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 `make analyze` passes
- [x] #2 the suite result is recorded: files, failures, each failure rerun alone
- [x] #3 the temp folder count is the same before and after
<!-- AC:END -->

## Notes

- 2026-12-19 (run 20261219T121849Z, ops main `b8a01f6`): `make analyze` clean (3 accepted infos). `make test` log `doc-wip/away-runs/20261219T121849Z.full-suite.log`: 1321 passed, 1 skipped, 1 failed in 10m31s; the failure `remote_branches_test` "fetch runs without a prompt, with ssh in batch mode and no hooks" is environment: this shell exports `GIT_SSH=...ssh.exe` so `batchSsh` returns null by design. Rerun alone with `GIT_SSH` unset: `remote_branches_test` 16/16 passed (`...remote-branches-rerun.log`). `%TEMP%/nvimos_*` count 12 before and 12 after; no stray processes.
- Ops `da338b1`, 2026-12-22: `make analyze` clean; default suite 1,012 passed, integration and verify files 382 passed, 1 skipped (run in slices, one file at a time).
