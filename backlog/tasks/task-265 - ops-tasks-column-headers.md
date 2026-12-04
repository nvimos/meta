---
id: TASK-265
title: 'ops Tasks: column labels above every list, a click sorts by that column'
status: In Progress
assignee: []
created_date: '2026-12-04'
labels:
  - ops
  - frontend
  - tasks
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 265000
priority: medium
---

## Description

Part of the OpenSpec change `ops-polish-2026` (milestone release26).

ops, Tasks mode: a click on a facet in the sidebar (Inbox, Open tasks, a status, a label, Changes,
Specs, Legacy notes, Milestones) shows a list under a header with the facet's name. The rows already
line up like a table (priority, id, status, title, checks), but nothing says what each column is,
and sorting is only the two sort buttons at the right of the header.

The user's request (2026-12-04):
- keep the facet's name in the header, above the list
- add a label above each column of the list, so the list reads like a table: the task's id, its
  title, and other columns depending on the view
- the rows look as they do now: no dividers between the columns, no grid; the labels just sit
  above the cells they name
- a click on a column's label sorts the list by that column; a second click on the same label
  turns the order round
- every facet gets this, not only the task lists

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 every Tasks view has a row of column labels between the header and the list, aligned with the cells of its rows
- [ ] #2 a click on a label sorts by that column; a second click on it reverses the order; the sorted column shows its direction
- [ ] #3 the rows look as before: no dividers, same heights and icons; the sort buttons in the header still work and agree with the labels
- [ ] #4 views that had no sorting (Inbox, Specs, Legacy notes, Milestones) keep their order until a label is clicked
- [ ] #5 a test clicks a label in each view and checks the order and its reversal
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] Open tasks: the labels sit above their cells; click Title, then Title again: A to Z, then Z to A
- [ ] Changes, Inbox, Specs, Legacy notes and Milestones each show their own labels and sort by a click
- [ ] the header still shows the facet's name and count; the rows look as before
