---
id: TASK-419
title: 'ops away: admin permissions for the scheduled task, and README'
status: To Do
assignee: []
created_date: '2026-12-19'
labels:
  - project:ops
  - away
  - docs
dependencies: []
ordinal: 419000
priority: medium
---

## Description

OpenSpec change `ops-away-admin-permissions` (status: Open proposal, not decided). `away enable`
needs administrator rights to register the scheduled task; when elevation fails the task stays
disabled and `away` warns on every run.

Options to weigh (from the proposal):
1. Keep admin rights; document the elevated-shell step.
2. Non-elevated fallback: run the tick loop in a background PowerShell window.
3. Auto-detect a disabled task and offer the background run.
4. Document only, no code change.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 README describes the scheduled task, why it needs admin rights, and the fallback
- [ ] #2 one of the options (or a hybrid) is chosen and built, or the proposal is closed as "document only"
<!-- AC:END -->

## Notes

Undecided: which option to take. See openspec/changes/ops-away-admin-permissions/proposal.md.