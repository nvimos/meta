---
id: TASK-240
title: 'ops Tasks: middle-wheel selection stays on the clicked row; only one highlight'
status: Needs Test
assignee: []
created_date: '2026-12-01'
labels:
  - ops
  - frontend
  - tasks
  - bug
dependencies: []
ordinal: 240000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

ops: two bugs in the Tasks main list when the middle mouse button has put the wheel in
item-step mode (`WheelMode`: wheel moves the cursor one row like Up / Down, accent line on the
pane edge).

1. **Selection jumps after a click.** Scroll with the wheel down into some group, click a row,
   then wheel again: the highlight leaves the row just clicked and lands somewhere else (often
   another category/group), instead of stepping from the clicked item.
2. **More than one row looks selected.** Somehow two (or more) rows can show as highlighted at
   once; further wheel steps move both. Only one current item was ever intended.

Likely tied to `TaskBrowser.selection` vs `TaskBrowser.cursor` (`lib/tasks/browser.dart`): `move`
steps from `cursor` when it still matches `selected`, while a click/`select`/`toggle` updates
`selected` and may leave `cursor` pointing at an old index in the flat item list (headers
skipped). Lock the intended rules into `PLAN.md` (Keys / Tasks / mouse wheel), then fix and cover
with tests.

No OpenSpec change unless the PLAN wording needs a longer design discussion.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 after a click (or keyboard select) on a list row, middle-wheel / Up / Down steps from that
      row, including when the list is grouped and the click was not the previous cursor
- [ ] #2 at most one list row shows the selection highlight at a time; wheel steps move only that
      highlight
- [ ] #3 `PLAN.md` states the locked behaviour: middle click toggles scroll vs step; in step mode
      the wheel moves the single current item; a click sets that current item; groups/headers are
      skipped the same way as `j` / `k`
- [ ] #4 tests cover click-then-wheel (no jump) and that selection stays a single key (no dual
      highlight from cursor/selection drift)
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] Tasks list, middle-click for step mode, wheel into a lower group, click a row, wheel again:
      highlight continues from the clicked row
- [x] repeat across facet/group changes: never two rows lit as selected at once
- [x] plain wheel (scroll mode) still scrolls the viewport without moving the selection unless
      Shift+wheel / step mode says otherwise

Checked 2026-12-09 (Ops `b7d8ab3`): widget test in the real Tasks view (`tasks_list_wheel_test`), simulated mouse, not the real window.

## Notes

- 2026-12-04, test round: a middle click over the Repos list did nothing; Tasks and Add and Ignore
  switch the wheel to step the cursor
  - the Repos list now sits in `WheelMode` as they do (a notch steps a row, Shift + the wheel the
    wheel step, the next middle click scrolls again)
  - the list never brought its cursor into view, so `j` or a step walked it off screen; every move
    now reveals its row; `test/repos_view_test.dart` steps past the bottom edge (nvimos-ops
    `6adb9f6`)
