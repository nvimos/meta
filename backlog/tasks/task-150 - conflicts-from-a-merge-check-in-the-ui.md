---
id: TASK-150
title: 'show the files that would conflict in the merge with another branch'
status: Done
assignee: []
created_date: '2026-11-15'
labels:
  - project:ops
dependencies: []
ordinal: 150000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

Ops should show, in the UI, which files would conflict if the current branch merged another branch,
and keep those files out of the normal file lists (they cannot be staged or committed cleanly until
the merge is done). The check must not touch the working tree or the index: a real `git merge
--no-commit` changes the checkout, and its `--abort` path only runs on failure, so a clean merge
would be left in progress. Use `git merge-tree --write-tree --name-only --messages <base> <other>`
(read-only), and parse its conflicted-file output.

The check runs when the user picks the branch to merge (Changes or Pull request), and its result
is shown where the file lists are, as a separate "Conflicts" group that the stage and unstage keys
skip.

## Acceptance Criteria

- [x] #1 the conflicting paths come from `git merge-tree --write-tree --name-only`, with no merge started
- [x] #2 no working-tree or index change happens during the check
- [x] #3 the conflicting files show in a "Conflicts" group, not in the STAGED or CHANGES lists
  (2026-11-28: built in the Pull request view's file list, not in Changes; decided the same day:
  Changes gets the group too)
- [x] #4 stage, unstage and discard keys skip the files in that group (Changes has no group yet)
- [x] #5 the group is empty and hidden when the merge is clean
- [x] #6 a failed check (no such branch, git error) shows the error text and leaves the lists as they were
  (2026-11-28: `PrState._conflictsIfMerged` swallows the error and shows no group)

## Notes

- 2026-12-14: closed on review, by decision of the project owner; all six acceptance criteria are
  checked and no boxes were changed here. AC #6 has a conflict between its text and its note: the
  text asks that a failed check show the error text, while the note records that
  `PrState._conflictsIfMerged` swallows the error and shows no group; recorded, not resolved.
