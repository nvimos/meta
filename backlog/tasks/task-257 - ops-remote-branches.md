---
id: TASK-257
title: 'ops: branches from every remote in the pickers, History ref filter and auto fetch'
status: To Do
assignee: []
created_date: '2026-12-03'
labels:
  - ops
  - git
  - ui
dependencies: []
ordinal: 257000
---

## Description

OpenSpec change `ops-remote-branches`. Every branch list reads only `refs/heads`, so branches that
exist only on a remote (GitHub, the Mac `m1`) can't be picked anywhere, and History draws only local
branches plus `origin/main`. The pickers of Pull request and Changes get a section per remote, a
tracked remote branch folds into its local row, History gets a ref filter and fetches on its own
every 5 minutes while shown. Two settings, global with a per-repository override: what picking a
remote branch does in Changes (Detach by default) and History's automatic fetch (on by default).

## Checks

- [ ] `branches()` returns remote-tracking branches with their remote, and ahead/behind for local
      branches, in `LocalBackend` and the relay
- [ ] `fetch({remote})` in both backends
- [ ] shared branch picker: local first, a collapsed section per remote, tracked remotes folded,
      filter across all, fetch key and button
- [ ] Pull request: remote refs on either side; merge and rebase dimmed for a remote head
- [ ] Changes: picking an untracked remote branch follows the setting (Detach, Track it, Ask),
      with the uncommitted-changes guard
- [ ] History: ref filter, labels for every remote, automatic fetch while shown, a failed fetch as
      a dim note in the header
- [ ] Settings: the two entries, each with "for this repository only"
- [ ] keys in the handler, Help and `PLAN.md`
- [ ] tests with a bare remote; the timer on the fake clock

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] Pull request compares `m1/mac-run/main` with `origin/main`
- [ ] Changes: picking `origin/<branch>` with no local twin checks it out detached; an edited
      file makes it ask first
- [ ] Track it for one repository only: a local branch is made there, other repos still detach
- [ ] History fetches when shown, and again after 5 minutes; offline it shows the note only
- [ ] History with two refs ticked draws only those two
