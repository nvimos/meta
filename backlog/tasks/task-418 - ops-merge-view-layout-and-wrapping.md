---
id: TASK-418
title: 'ops merge view: panes line up, head follows the merge, side panels give the width back'
status: Needs Test
assignee: []
created_date: '2026-12-19'
labels:
  - project:ops
  - merge
dependencies:
  - TASK-310
ordinal: 418000
priority: medium
---

## Description

Change: `ops-merge-view-trials` (section 3). Found by the user, 2026-12-19, on a real merge of
`PR-merge-view-trials` into `main` started from History, Lanes, "merge this into main". Read from
one screenshot only; no code was opened, so every cause is a guess until checked. The full
description with pixel positions: `ops meld view 2026-12-19 222936.png` in the user's
Screenshots folder.

What is wrong, in order of weight:

1. The three panes wrap differently. Ours and theirs clip a long line at the pane edge (no
   ellipsis, no scrollbar seen); the result pane wraps the same line onto two or three rows. The
   result rows are taller, so the panes fall out of line after the first long line and cannot be
   compared row by row.
2. The highlighted hunk in the result pane is drawn wrong. The band keeps a two-line height while
   its text wraps: a line looks drawn twice with a strike-through, the next one overlaps
   `const keyTable = [`, and the hunk's icons sit on top of the text.
3. The head picker (`PR-verify-remote-branches`) does not match the merge in the heading
   (`PR-merge-view-trials into main`). Probably the Pull request mode's last head, not set by the
   merge started from Lanes.
4. FILES CHANGED and COMMITS show 0 during a merge with two files left. Probably follows from 3.
5. The two left columns take 745 of 2046 px (36 percent): the pickers, an empty FILES CHANGED and
   COMMITS, and a second column that holds only the two conflicted files.

Decided by the user, 2026-12-19, for 5: the conflicted files, with their `nvim` and `add`
buttons, go into the ordinary file list, and that list can be switched off to give the whole
width to the comparison. The switch is not remembered, per project or otherwise: Ops starts
with the list shown.

Recommendations, not decisions: fold the base, head and commits blocks into one heading line
while a merge runs; give the list a key.

Small points: the file name is cut off with no tooltip; `Meld`, `base` and `commit` / `finish`
have no visible meaning; theirs is cut by the window edge.

Read `PR-merge-view-trials` (worktree `../nvimos-ops-merge-trials`, not made by this task)
before changing anything: it may already cover part of this.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 ours, result and theirs use one wrapping policy and their rows stay level below a long line (a widget test with a line wider than the pane)
- [x] #2 the result pane's hunk band and icons never cover text (a test, and a window case)
- [x] #3 the head shown is the head being merged, from Lanes and from Pull request
- [x] #4 during a merge, the file and commit lists show what the merge changes, not 0
- [x] #5 the conflicted files, with `nvim` and `add` on their rows, are in the ordinary file list, which can be switched off to give the whole width to the comparison; Ops starts with it shown every time
- [x] #6 while the file list is hidden, "file n of m" shows beside the existing previous and next
- [x] #7 a cut-off file name has an ellipsis and a tooltip, `commit` and `finish` say how they differ, and theirs is not clipped by the window edge
- [x] #8 the window case `verify-merge-view-*` for the changed parts runs and its report is linked here
<!-- AC:END -->

## Notes

Hints from a first look at the code, unchecked:

- #1: the result pane's `TextField` wraps and `MergeLines` does not; `softWrap: false` on the
  result would match them. Wrapping everywhere with equal row heights is the other way.
- #3: either `session.pr.pick(base:, head:)` when a merge starts from Lanes, or have the conflict
  view show `c.base` and `c.head` only (it cannot drift).
- #4: derive the lists from `MergeConflict.base` and `.head`, not from the pickers.

### Away run 20261219T230925Z: built on `PR-merge-view-layout` (cb28f0b, not merged)

Status `Needs Test`: every AC is proved; the user decides `Done`.

- #1, #2 (the band and the buttons), the row height: `test/merge_view_layout_test.dart` ("a long
  line does not wrap: the result field is laid out at its own width", "a multi-line chunk keeps one
  row per line", "the band and the buttons never cover the result text"). They check the result
  field's laid-out width against the pane's, the row's height against its line count, and that no
  icon's rectangle overlaps the text's.
- #2's window half: `results/verify/merge-view-layout/report-2.md` and its screenshots: the band is
  one row per line and the buttons sit right of the text (read from the screenshot; the probe reads
  words, not paint, so the case cannot assert it).
- #3, #4: `test/pr_merge_view_test.dart` "a merge started elsewhere moves the pickers and the
  lists to it" (the merge is started the way History does it, not through the view); the window
  case checks the heading and the head picker agree.
- #5, #6: `test/pr_merge_view_test.dart` "the merge files are in the ordinary list, with nvim and
  add, and it hides"; `report-2.md` (checks list-files, list-hidden, list-back).
- #7: the tooltip and the commit/finish hint are in the same two tests; the window case checks the
  hovered tooltip; theirs' right padding is read from the screenshot.
- #8: `report-2.md` (verify-merge-view-layout, verified) and `report-3.md`
  (verify-merge-view-combine, still verified after the layout change).

Not covered: a merge started from History Lanes in the real window (the picker sync is a widget
test); `commit` and `finish` pressed through; the hands-on Verify boxes below, for the user.

Second opinion: `tool/away/review.sh` was asked for; the reviewer model failed twice with a
protocol error (`messages[2].reasoning_details: cannot preserve this message field across
protocols`), so there is no review.

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] merge a branch with long-line conflicts from History, Lanes: the three panes line up and the heading and head agree
- [ ] hide the file list: the comparison takes the whole width and previous / next still change file
