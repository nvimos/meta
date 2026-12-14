---
id: TASK-277
title: 'ops: split ChangesState concerns and thin shell.dart'
status: Done
assignee: []
created_date: '2026-12-07'
labels:
  - project:ops
  - maintainability
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 277000
priority: medium
---

## Description

Part of OpenSpec change `ops-maintainability`.

Split `lib/state/changes.dart` (~900 lines) into diff cache/prefetch, stage actions, commit
message, and pane motion helpers behind the same state type the view uses. Thin `shell.dart`
(~790 lines) into keys vs mode stack vs status/debug chrome files. No product behavior change.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Changes view and state tests pass; shell mode/focus tests pass
- [x] #2 each new file has one clear concern under ~500 lines where practical
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] mode switch, Alt+[/], Changes stage and diff prefetch still feel the same

## Notes

- 2026-12-14: closed as done, by decision of the project owner. The status and checkboxes were
  already set in the working tree and were left unchanged; they were not re-verified here.
