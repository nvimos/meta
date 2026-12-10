---
id: TASK-308
title: 'ops merge: finish in two steps, commit on merge/<head>, then merge into base'
status: To Do
assignee: []
labels:
  - ops
  - merge
created_date: '2026-12-10'
dependencies: []
ordinal: 308000
priority: medium
---

## Description

The conflict view's finish commits the merge and moves base in one click, so a resolution reaches
base untested. Split it: **Commit** commits in the merge worktree and puts it on a branch
`merge/<head>`, base untouched, so I can test and fix there; **Merge into <base>** then
fast-forwards base to that branch and cleans up. Base is whatever the pair's base is, not
necessarily `main`.

The user, 2026-12-10: the worktree stays where it is now (`%TEMP%`); the old one-click finish stays
as an option, though it will probably go later; the branch is `merge/<head>`.

Proposal: `openspec/changes/ops-merge-finish-split` (use cases, open points, technical notes).

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] Commit leaves base where it was; `merge/<head>` shows in History's Unmerged map
- [ ] a commit added in the merge folder goes into base with Merge into <base>
- [ ] Finish still works in one click
