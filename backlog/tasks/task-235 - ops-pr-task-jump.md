---
id: TASK-235
title: 'ops: from a pull request to its task, and back'
status: Done
assignee: []
created_date: '2026-11-28'
labels:
  - project:ops
  - tasks
  - pr
dependencies:
  - TASK-238
ordinal: 235000
---

## Description

Buttons that follow the commit marks from `ops-commit-task-marks`. A pull request header opens the task or proposal the commits name. A task or proposal opens the local review of the branch whose commits name it. Several matches stay a menu. No mark means no new button. Proposal: `openspec/changes/ops-pr-task-jump`.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 the review header jumps to each task and proposal the commits name, and shows an unknown id as text
- [x] #2 a task and a proposal open the review of the one matching branch, or a menu when there are two
- [x] #3 a hand link with no commit marks still opens that branch
<!-- AC:END -->
