---
id: TASK-231
title: 'ops: close unsubscribes before it disposes'
status: To Do
assignee: []
created_date: '2026-11-28'
labels:
  - ops
  - frontend
  - improve-grok47-nov-28
dependencies: []
ordinal: 231000
---

## Description

ops: closing the app with a repo connected disposes the rail, the workspace and the task selection
while the mode views are still listening. A debug build asserts `ChangeNotifier was disposed with
active listeners` on every such close. Proposal: `openspec/changes/ops-dispose-listeners`.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 disposing the shell with a connected repo, Tasks opened, does not throw "disposed with active listeners"
- [ ] #2 the same dispose without opening Tasks is clean
- [ ] #3 a mode switch does not unsubscribe or dispose the views early
<!-- AC:END -->
