---
id: TASK-418
title: 'ops merge view: panes line up, head follows the merge, side panels give the width back'
status: To Do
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

The user's idea for 5 (2026-12-19): the conflicted files, with their `nvim` and `add` buttons,
go into the ordinary file list, and that list can be switched off to give the whole width to the
comparison. The agent's recommendation, not a decision: also fold the base, head and commits
blocks into one heading line while a merge runs; give the list a key and remember the choice for the session only (not per project);
show "file 1 of 2" with the existing previous and next while it is hidden.

Small points: the file name is cut off with no tooltip; `Meld`, `base` and `commit` / `finish`
have no visible meaning; theirs is cut by the window edge.

Read `PR-merge-view-trials` (worktree `../nvimos-ops-merge-trials`, not made by this task)
before changing anything: it may already cover part of this.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 ours, result and theirs use one wrapping policy (set the result TextField to softWrap: false to match MergeLines) and their rows stay level below a long line (a widget test with a line wider than the pane; optional horizontal scroll)
- [ ] #2 the result pane's hunk band and icons never cover text (a test, and a window case)
- [ ] #3 the head shown is the head being merged, from Lanes and from Pull request: sync session.pr.pick(base:, head:) when a merge starts from Lanes, or have the conflict view show c.base/c.head only
- [ ] #4 during a merge, the file and commit lists show what the merge changes, not 0, deriving from MergeConflict.base/head rather than the pickers
- [ ] #5 the conflicted files, with nvim and add on their rows, go into the ordinary file list, which can be toggled off to give the whole width to the comparison; the toggle is remembered for the session only (not per project)
- [ ] #6 while the file list is hidden, show "file n of m" with the existing previous and next controls
- [ ] #7 truncated file names get an ellipsis and a tooltip; commit vs finish are clarified (labels/tooltips); theirs has a scrollbar or right padding so it is not clipped
- [ ] #8 the window case `verify-merge-view-*` for the changed parts runs and its report is linked here
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] merge a branch with long-line conflicts from History, Lanes: the three panes line up and the heading and head agree
- [ ] hide the file list: the comparison takes the whole width and previous / next still change file
