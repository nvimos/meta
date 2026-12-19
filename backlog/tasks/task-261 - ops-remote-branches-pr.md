---
id: TASK-261
title: 'ops: Pull request base and head may be remote branches'
status: Needs Test
assignee: []
created_date: '2026-12-03'
labels:
  - project:ops
  - git
  - ui
dependencies:
  - TASK-259
ordinal: 261000
---

## Description

OpenSpec change `ops-remote-branches`, the Pull request slice. Base and head each take any branch
from the shared picker, local or remote (a tracked remote included: `origin/main` as base is the
point). Merge and rebase need both sides local; otherwise dimmed, with a tooltip. The defaults stay
local. A local base or head that is behind its upstream (and not ahead) gets the fast-forward bar.

## Checks

- [ ] base and head stored as shown (`main`, `origin/main`, `m1/mac-run/main`); git gets the full
      ref (`refs/heads/…`, `refs/remotes/…`) in log, diff, `merged` and the stack, both backends
- [ ] merge and rebase only when both are local; the tooltip names the blocking side
- [ ] default seeding unchanged (it reads the local `branches()`)
- [ ] fast-forward bar (`main is 3 behind origin/main · Fast-forward`, close button) for a local
      base or head with `behind > 0` and `ahead == 0`; none when diverged; a closed bar returns only
      when the upstream moves; the click calls TASK-257's `fastForward` and reloads
- [ ] tests: remote head dims, remote base dims, local / local merges, two remote refs list the
      files, a local branch named `origin/x` stays apart from the remote one; the bar shows when
      behind, not when diverged, and fast-forwards

## Verify

Hands-on checks, kept apart from the build steps.

- [x] base `origin/main`, head `m1/mac-run/main`: the file list is the comparison; Merge and Rebase
      dimmed with a clear tooltip
- [x] local into local: merge works as today
- [x] base `main` behind `origin/main`: the bar asks; Fast-forward moves `main`, the list updates

## Notes

- 2026-12-19 (TASK-407, run 20261219T120856Z, branch `PR-verify-remote-branches`): real-window case `tool/interactive/cases/verify-pr-remote-refs.ps1` verified 4/4 in `results/verify/verify-remote-branches/report-1.md` (files shows `from-mac.txt`; Merge/Rebase tooltips name both remote sides; clicking both is inert); `verify-pr-remote-fast-forward.ps1` verified 3/3 in `report-3.md` (bar "main is 1 behind origin/main", main moved to origin/main, comparison reloads without upstream.txt). Both use a local bare `m1` (the Mac is gone) and real keys/window. Local-into-local merge proof: `test/pr_state_test.dart` (8 passed; "merge puts head into base with a merge commit") and `test/local_changes_test.dart` (3 passed; "Pull request: a clean merge works locally...").
- Widget/plain remote proof: `test/pr_remote_test.dart` (10 passed: remote refs files/commits, remote head/base dims and tooltip, local branch named `origin/x` apart, bar behind/diverged/return, fast-forward, dirty base, modal Cancel). `make analyze` clean.
- 2026-12-19 (run 20261219T121849Z, commit `77e69af`): final clean `report-8.md` (`result-b21d490-8.json`) verifies `verify-pr-remote-refs` 4/4 and `verify-pr-remote-fast-forward` 3/3 after the review fixes (merge tooltip gone before hovering rebase; wording); `pr_state_test` merge test passed.
