---
id: TASK-305
title: 'ops interactive: a run replaces the report and the result file of the run before'
status: Needs Test
assignee: []
created_date: '2026-12-09'
labels:
  - project:ops
  - testing
  - verification
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 305000
priority: low
---

## Description

`results/verify/report.md` and `results/verify/result-<commit>.json` are written from scratch by each
run. A run of one case (`case=verify-x`) therefore replaces the report of the others, and a second
run on the same checkout state replaces the first run's JSON, including a failed first run that
is worth keeping. Seen on 2026-12-09 while running the TASK-160 cases one at a time: the report held
only the last case, and I ran both together again to get one complete report.

The screenshots already survive (a run removes only the pictures of the cases it runs again). The
report and the JSON can do the same: a run replaces the entries of its own cases and leaves the
rest.

**Superseded 2026-12-09 by TASK-306** (the user): nothing is overwritten, every run's files end in
its number (`-1`, `-2`, `-3`). What was built here (the keep-by-case merge, branch
`PR-ti5-sonnet-task-305`) is taken out again on `PR-ti5-sonnet-task-306`; the two are one stack, so
landing the stack lands the numbering and not the merge. The `started` time and the case's
description that the JSON gained here stay.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 a run of one case keeps the other cases' sections in `report.md`, with the run time of each
  - within one checkout state: a new commit, or clean after dirty, starts a new file
- [x] #2 `result-<commit>.json` is merged by case name, so a second run of one case does not drop the others
- [x] #3 a failed run is kept in the JSON until the same case runs again
  - proven without a window, through the reader on a made-up JSON with a failed case; not by a real failed run
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] run two cases, then one of them: the report and the JSON still hold both
  - 2026-12-09 in the real window (Ops branch `PR-ti5-sonnet-task-305`; not merged): two cases in two
    runs, then one again: the report and the JSON held both, each with its own run time
