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

- [ ] base `origin/main`, head `m1/mac-run/main`: the file list is the comparison; Merge and Rebase
      dimmed with a clear tooltip
- [ ] local into local: merge works as today
- [ ] base `main` behind `origin/main`: the bar asks; Fast-forward moves `main`, the list updates
