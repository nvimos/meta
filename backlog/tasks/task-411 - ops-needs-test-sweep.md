---
id: TASK-411
title: 'ops: sweep the remaining Needs Test tasks for boxes a test already proves'
status: To Do
assignee: []
created_date: '2026-12-19'
labels:
  - project:ops
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 411000
---

## Description

Change: `release26-final-spring` (openspec/changes/release26-final-spring).
Source tasks (their Needs Test / Verify boxes): all project:ops tasks with status Needs Test not named in TASK-407 to 410.

List the project:ops tasks that are Needs Test and have open boxes. For each box, find a widget, TestNvim or verify result that already proves it (`results/verify/`, the test files) or write one. Record the evidence in the task. Never set a task to Done: the user does. Skip TASK-210 (closed), and the preview tasks TASK-202 and TASK-206 (the user used them).

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 a table in the task notes: task, box, proved by (test or report), or open and why
- [ ] #2 new tests pass and analyze is clean
- [ ] #3 no task status is changed to Done
<!-- AC:END -->
