---
id: TASK-246
title: 'ops: staging the selected file moves the selection to its neighbour, not with the file'
status: Done
assignee: []
created_date: '2026-12-02'
labels:
  - ops
  - frontend
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 246000
---

## Description

ops, Changes mode: today the selection follows a file that is staged or unstaged to the other list
(`ChangesState._followMove`). So when I am at the top of CHANGES, hover the first file and click its
add button, the file goes to STAGED and the diff (Unified or Split) still shows it, while the row I
am looking at in CHANGES is now the next file. I want to keep working down the list I am in.

Part of the OpenSpec change `ops-polish-2026` (milestone release26).

New behavior: when the file that moves is the selected one, the selection stays in the list it left
and goes to the file that took its place (the next one in the order shown), or to the one above when
it was the last. The diff shows that file, and the keyboard stays on that list.

- the same both ways: unstage from STAGED selects the next staged file
- the same for the mouse (the add button, the checked box) and the keys (`-` on a whole file)
- a folder button or Stage / Unstage all that takes the selected file: the selection goes to the
  nearest file left in that list after the moved ones
- the list is empty after the move: the selection follows the file to the other list, as today
- the moved file was not the selected one: the selection stays where it is
- the click is optimistic: the selection and the diff request move at once, not after git answers;
  the refresh keeps it, or puts the file back if staging failed

The same in Add and Ignore (one list in sections): when add, untrack, ignore or delete takes the
cursor row out of its place, the cursor and the highlight go to the next row still there, else the
one above, and the preview shows it; with no other row left the cursor follows the file to its new
section. Not in Pull request: its files don't move.

PLAN.md, Changes and Add and Ignore modes, describes the rule (in the same commit as the code).

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 staging the selected file of CHANGES selects the next file in CHANGES (the one above when it was the last) and loads its diff
- [x] #2 unstaging the selected file of STAGED does the same in STAGED
- [x] #3 mouse button and the keys (`t`, Space, `u`) behave the same
- [x] #4 the last file of a list: the selection follows it to the other list
- [x] #5 staging a file that is not selected leaves the selection alone
- [x] #6 Add and Ignore: add, untrack, ignore and delete of the cursor row put the cursor on the next row still there (the one above at the end)
- [x] #7 a state test in `test/` covers the cases above (no widgets needed)
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] at the top of CHANGES, click the add button of the first file: the second file is selected and its diff shows, Unified and Split
- [x] the same with `-` on the keyboard, then `j` moves on from there
- [x] stage the last file of CHANGES: the one above it is selected
- [x] unstage a file from STAGED with its checked box: the next staged file is selected
- [x] Add and Ignore: `+` on an untracked row, then the eye on another: each time the row below is highlighted and previewed
