---
id: TASK-234
title: 'ops history graph: branches and commits as a tree, with a commit detail'
status: In Progress
assignee: []
created_date: '2026-11-28'
labels:
  - ops
  - frontend
  - history
dependencies: []
ordinal: 234000
---

## Description

ops: the History mode is a placeholder. A Graph view: commits newest first with lanes and branch
labels, each commit coloured by the branch it came on, stacked pull requests as bands, and a commit
detail (message, author, date, files changed) with the diff of a file. A first cut to look at and
work from (asked 2026-11-28).

Change: `openspec/changes/ops-history-graph/`

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 the History mode shows the graph of the local branches: lanes, labels, subject, author, date, hash
- [ ] #2 each commit names the branch it came on, also for a merged and deleted branch
- [ ] #3 a branch stacked on another shows as a band headed with its name and parent
- [ ] #4 a commit's detail shows its message, author, dates, parents and changed files; a file opens its diff
- [ ] #5 both backends answer `graph` and `commit`; tests on fixture output and a small repo
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] open History on nvimos-ops: the branches and merges read as in `git log --graph`
- [ ] click a commit that came from a merged PR branch: the detail names that branch
- [ ] step with `j` / `k`, Right into the files, Right into the diff, and back
