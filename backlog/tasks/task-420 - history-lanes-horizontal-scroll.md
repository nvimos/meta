---
id: TASK-420
title: 'ops history lanes: horizontal scroll / drag when lanes exceed the view'
status: Needs Test
assignee: []
created_date: '2026-12-19'
labels:
  - project:ops
  - history
  - lanes
dependencies: []
ordinal: 420000
priority: medium
---

## Description

Change: `ops-history-lanes` (section: layout). The Lanes view can show more branches than fit
horizontally, but there is no horizontal scrollbar and no mouse-drag to pan. The user wants
click-and-drag panning (and/or a horizontal scrollbar) so the whole lane set is reachable.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 when the lanes exceed the viewport width, a horizontal scrollbar appears (or drag panning works)
- [x] #2 dragging with the mouse pans the lanes horizontally
- [x] #3 vertical scrolling still works and the two do not fight
- [x] #4 a window case `verify-history-lanes-scroll` runs and its report is linked
<!-- AC:END -->

## Notes

Attached to openspec/changes/ops-history-lanes. Undecided whether scrollbar, drag, or both.

### Away run 20261219T230925Z: built on `PR-merge-view-layout` (7b5a4bf, not merged)

Status `Needs Test`: every AC is proved; the user decides `Done`. Both: the scrollbar and the drag.

- #1, #2, #3: `test/history_view_test.dart` "the lanes pan with the mouse across, and the two
  scrolls do not fight (TASK-420)" - the real LanesView at a window smaller than the map: a mouse
  drag scrolls down and leaves the across position alone, a mouse drag across pans and leaves the
  down position alone.
- #4: `results/verify/merge-view-layout/report-6.md` (verify-history-lanes-scroll, verified). It
  checks only that the map is wider than the window: the harness's `drag:` token does not deliver
  a drag to Flutter yet, so the panning itself is the widget test's.
- The horizontal scrollbar is the across scroll's, at the bottom of the view (the across scroll is
  the outer one); the vertical scroll keeps its own.

Second opinion: none (the reviewer model failed twice with a protocol error).

### Away run 20261219T235426Z: a second branch, `PR-history-lanes-scroll` (adb6ceb)

Ran at the same time as 20261219T230925Z on this machine, before either merged. Also both: a
horizontal scrollbar on the lanes' own controller, and a mouse drag (the mouse added to the drag
devices over the lanes only; `DragStartBehavior.down`, so a fast drag that arrives as one move
still pans the whole way). The wheel stays the list's.

- #1, #2, #3: `test/history_view_test.dart` "a narrow Lanes view pans by mouse drag and has a
  scrollbar; the wheel still scrolls the list" and "a Lanes view that fits does not pan" (as
  Windows): the thumb is painted at the view's bottom edge and moves with the pan, a drag from a
  pill pans, a coalesced move pans, and the wheel scrolls the list and not the lanes.
- #4: `results/verify/history-lanes-scroll/report-9.md` (verify-history-lanes-scroll, verified
  2/2): a real window, dragged left and right, moves a pill each way.
- Reviewer (beam-contributor): fix first; the fixed findings were the guessed pumps, the mixed
  run artifacts in the branch and a missing note on the wheel routing.

Both branches implement this task; the user picks one to merge.