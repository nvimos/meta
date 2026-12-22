---
id: TASK-297
title: 'ops: a quick planning edit can leave the screen stale'
status: Needs Test
assignee: []
created_date: '2026-12-08'
labels:
  - project:ops
  - bug
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 297000
priority: medium
---

## Description

Found 2026-12-08 while building `ops-deadlines`; an older race, in all planning edits, not fixed.

If the watcher reads a file after an edit shows on screen but before the write lands, the old text
goes back into memory. The file on disk is right. Ops then ignores the notice of its own write, so the
screen can stay old until a git hint, the 5-minute check or `r`.

Seen in a widget test, where writes are slow on purpose. How often it happens in the app is not known.
`test/deadlines_view_test.dart` waits between edits (`quiet`) to avoid it.

## Acceptance Criteria

- [x] a test shows the race (a read between the optimistic change and the write)
- [x] after such an edit the screen shows what the file holds, without `r`
- [x] the wait in the deadlines test can go

## Notes

- 2026-12-22: built in Ops `38703b4` (a planning read older than a write is rejected). `test/deadlines_view_test.dart`
  passes, with "a watcher read during a slow write does not put the old date back" and without the `quiet` wait.
