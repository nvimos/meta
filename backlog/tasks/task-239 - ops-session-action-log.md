---
id: TASK-239
title: 'ops session action log: auto-Done visible in Log with task link and copy'
status: Needs Test
assignee: []
created_date: '2026-12-01'
labels:
  - ops
  - frontend
  - tasks
  - log
dependencies: []
ordinal: 239000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

ops: when ticking the last Verify box auto-moves a task to Done, that action should show up in the
Log (console) for the session — title naming the completed task, detail with a way back to the task,
and a control to copy this session's actions. Session-memory first; optional Prefs persistence and
a wider set of logged actions are open questions in the proposal.

Change: `openspec/changes/ops-session-action-log/`

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 auto-Done (all boxes ticked) adds a Log entry that names the task as completed
- [ ] #2 the entry's detail can open that task again (jump or agreed affordance)
- [ ] #3 Log offers copy of this session's agreed action lines to the clipboard
- [ ] #4 v1 stays in-process unless the proposal decides otherwise; open questions resolved before build
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] tick the last Verify box on a Needs Test task: Log shows the completion; detail reaches the task
- [x] copy session and paste: the completion line is there
- [x] restart: session log empty again (if v1 stays non-persistent)

Checked 2026-12-09 (Ops `b7d8ab3`): widget and state tests (`auto_status_test`, `log_view_test`), not the real window; the restart box by reading `lib/state/log_state.dart`, which stores nothing.
