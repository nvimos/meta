---
id: TASK-254
title: 'ops: Page Up / Page Down scroll a page less one item, so the last row seen stays on screen'
status: Needs Test
assignee: []
created_date: '2026-12-03'
labels:
  - project:ops
  - keys
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 254000
priority: low
---

## Description

Part of the OpenSpec change `ops-polish-2026` (milestone release26).

ops: Page Up and Page Down swap the whole view out, and I lose my place. In a list, a file preview
or a diff, a page key should scroll slightly less than what the view shows: if it shows 10 items, it
scrolls 9; if it shows 25, it scrolls 24. Scrolling down, the item that was at the bottom ends up at
the top, so I can read on from where I was. Scrolling up, the top item ends up at the bottom.

- no fixed numbers: the step follows the view's height (a page less one item, about 90-95% on a
  normal view), never more than one item less than a page
- lists with a cursor (Changes, Pull request, Add and Ignore, History, Log, Tasks, Repos): the
  cursor moves by the same number of rows, and the list scrolls with it
- panes that scroll by pixels (the diff, the preview, Help): one line of text less than the view
- today no mode binds the page keys; Flutter's default scroll action takes them and moves 80% of the
  viewport, and in a cursor list it scrolls without moving the cursor

The keys go into the three places (the handler, `keyTable` in `help_view.dart`, PLAN.md's Keys).

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Page Down in a cursor list moves the cursor and the view by the visible rows less one; the row that was last is first; Page Up mirrors it
- [ ] #2 Page Down / Page Up in the diff, the preview and Help scroll the view less one line
- [ ] #3 the step comes from the view's height, not a constant; a resize changes it
- [ ] #4 at the ends the step stops at the first or last item without overshooting
- [ ] #5 tests drive it in a list and a pixel pane; Help and PLAN.md list the keys
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] Changes or Add and Ignore with a long list: Page Down puts the last visible row at the top, the cursor on it
- [x] a diff: Page Down keeps the last visible line at the top
- [x] the preview of a long file: the same
- [x] Page Up back: the view returns to where it was

Checked 2026-12-09 (Ops `b7d8ab3`): widget tests (`page_step_test`, `add_ignore_preview_page_test`), not the real window.

## Notes

- 2026-12-04, test round: Page Up / Down in Add and Ignore's preview paged the list, not the preview
  - the build tested predated nvimos-ops `eb1945f` (Tab and Right reach the side pane), which gave
    the preview the keys; with it, a click in the preview or Right from the list pages it
  - the step still used an 18 px line where a preview line is 16.9 (`T.code`); it now uses
    `PreviewPane.lineHeight`; `test/add_ignore_preview_page_test.dart` pins raw text and rendered
    markdown (nvimos-ops `9be0c1d`)
- 2026-12-19 (TASK-409, run 20261219T121849Z): `test/page_step_test.dart` (5 passed, concurrency=1) and `test/add_ignore_preview_page_test.dart` cover the paging steps; all four Verify boxes remain checked from 2026-12-09; `make analyze` clean.
