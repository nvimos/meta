---
id: TASK-261
title: 'ops: Pull request base and head may be remote branches'
status: To Do
assignee: []
created_date: '2026-12-03'
labels:
  - ops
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
local (open question in the proposal: `origin/main` as base when local main is behind).

## Checks

- [ ] base and head stored as shown (`main`, `origin/main`, `m1/mac-run/main`); git gets the full
      ref (`refs/heads/…`, `refs/remotes/…`) in log, diff, `merged` and the stack, both backends
- [ ] merge and rebase only when both are local; the tooltip names the blocking side
- [ ] default seeding unchanged (it reads the local `branches()`)
- [ ] tests: remote head dims, remote base dims, local / local merges, two remote refs list the
      files, a local branch named `origin/x` stays apart from the remote one

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] base `origin/main`, head `m1/mac-run/main`: the file list is the comparison; Merge and Rebase
      dimmed with a clear tooltip
- [ ] local into local: merge works as today
