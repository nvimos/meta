---
id: TASK-238
title: 'ops: a commit says which task and proposal it belongs to'
status: Done
assignee: []
created_date: '2026-11-28'
labels:
  - project:ops
  - tasks
  - git
dependencies: []
ordinal: 238000
---

## Description

The link from a pull request to a task or a proposal has to be text in the commit, so it works in any repository and not only in projects I named myself. A hash line (`#TASK-17`) and trailers (`Task:`, `Proposal:`) are both written. A bare `#17` is not a task. Proposal: `openspec/changes/ops-commit-task-marks`.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 a hash line or a trailer matches a task or proposal id loaded in this repository
- [x] #2 a bare issue number does not match a task id that merely ends with that number
- [x] #3 a hand link still wins, and a branch with no marks still matches by name
<!-- AC:END -->
