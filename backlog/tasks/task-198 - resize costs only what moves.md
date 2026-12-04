---
id: TASK-198
title: 'resize costs only what moves'
status: In Progress
assignee: []
created_date: '2026-11-20'
labels:
  - frontend
  - ops
  - performance
dependencies: []
ordinal: 198000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

The Add and Ignore side pane showed how a resize should work (TASK-191): the edge anchors on the
pointer, only the pane listens to the width, and the content keeps its widget instances. Carry the
same pass to the other resizes. The Help mode rebuilds all key rows and spans on every window width
change (80-220 ms per frame in a widget test); its split and columns only depend on the column count
and the search query, so they can be cached and a resize becomes layout only. The Pull request and
Changes left panes added drag deltas to the last built width; since 2026-11-20 they anchor on the
pointer too (`ResizablePane`). Left: the hands-on check (tasks.md 2.4).

Change: `openspec/changes/ops-cheap-resizes/`.

## Notes

- 2026-12-04: hidden modes no longer lay out on a window resize (ops branch
  `PR-hidden-mode-layout`, `b0ddca7`, not merged yet). `ShownStack` (`lib/ui/shown_stack.dart`)
  replaces the shell's `IndexedStack`: every child is laid out once as its own relayout boundary;
  then the shown one gets the new size and a hidden one keeps its old constraints, laid out again
  only when it changes itself, so nothing is left dirty (what broke the 2026-11-20 try).
  Per width change, files fixture, debug widget test (`test/shell_resize_test.dart`):

  | Shown mode | Before | After |
  |---|---|---|
  | Help | 157 ms, 4,560 layouts | 17 ms, 122 layouts |
  | Changes | 121 ms, 4,464 layouts | 40 ms, 369 layouts |
  | Tasks | 97 ms, 4,488 layouts | 39 ms, 168 layouts |
