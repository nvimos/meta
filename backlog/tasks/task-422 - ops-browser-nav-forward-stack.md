---
id: TASK-422
title: 'ops ui: the mouse back and forward buttons as a browser history stack'
status: To Do
assignee: []
created_date: '2026-12-21'
labels:
  - project:ops
  - ui
  - navigation
dependencies: []
ordinal: 422000
priority: medium
---

## Description

Change: `ops-back-at-start` (the forward companion of its back stack). `NavHistory`
(`lib/ui/nav_history.dart`) already keeps `_back` and `_forward`, and the shell handles both
mouse buttons (`_onPointerDown`, `lib/ui/shell_modes.dart:196-199`). But every jump in the app is
recorded back-only: `push(NavPlace(...))` without a `to:` place (`shell_modes.dart:36,170`,
`lib/ui/tasks/tasks_view.dart:368`, `lib/ui/add_ignore_view.dart:459`), so `_forward` is always
empty and the forward button does nothing. Only `nav_history_test.dart` exercises forward, by
calling it directly.

The wanted behavior, as a browser has it: a jump is repeatable.

- In Pull request, base `main`, head a feature branch; the commits line names a task and a
  proposal. A click on the proposal opens Tasks with that proposal active.
- The mouse's back button returns to Pull request, same base and head.
- The mouse's forward button goes to the proposal again, with it active.
- Inside Tasks, a link opens another task; back walks every step back, forward replays them in
  order. A new jump (not a replay) clears the forward trail, as browsers do.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 a jump records how to repeat it (`to:`), or is documented as back-only; `_forward` is not always empty in the app
- [ ] #2 a widget test: Pull request with base main and a feature head, the commits line's proposal click opens Tasks with it active; back returns to Pull request; forward returns to the proposal
- [ ] #3 a widget test presses `kForwardMouseButton` (none does today; back has several)
- [ ] #4 a task-to-task link: back walks every step back, forward replays every step
- [ ] #5 a new jump after a back clears the forward trail (the browser rule), pinned by a test
- [ ] #6 `nav_history_test` still passes; analyze clean

## Notes

Attached to openspec/changes/ops-back-at-start, whose stack this completes. The Pull request
scenario needs a fake backend with two branches and a commit that names a task and a proposal
(`lib/tasks/commit_marks.dart`).
