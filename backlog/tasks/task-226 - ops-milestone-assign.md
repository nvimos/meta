---
id: TASK-226
title: 'ops milestone assign: plan tasks and proposals for milestones by hand'
status: Done
assignee: []
created_date: '2026-11-28'
labels:
  - project:ops
  - tasks
  - milestones
dependencies: []
ordinal: 226000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

ops: milestones are mostly worked out by the app (the task's `milestone:` field, else the archive date, else "Next"); a proposal without a task can't be planned at all and a task only by editing its file. Let the user pick a milestone for a task or a proposal where it is shown, with one owner per proposal so two files never disagree.

Change: `openspec/changes/ops-milestone-assign/`

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 a Milestone menu in the task's detail writes the task's `milestone:` field
- [x] #2 the same menu on a change writes to its task when it has one, else a `Milestone:` line in `proposal.md`
- [x] #3 the Milestones view moves a change with "Move to…" in its right-click menu
- [x] #4 a new name becomes a planned milestone; archive date and "Next" stay the fallback
<!-- AC:END -->

## Notes

- 2026-12-04, found in the hands-on test: TASK-245 (`milestone: release26`) never showed in the
  Milestones view. The view listed only OpenSpec changes, each with the one task its Status line
  names; tasks sharing a proposal (`ops-polish-2026` has a dozen) or with none were missing.
  Fixed on ops branch `PR-milestone-tasks` (`6e7c2b2`, not merged): a milestone lists every task
  planned for it, under the proposal it names (`Part of the OpenSpec change` / `Change:` line,
  else the change naming it), a proposal planned elsewhere dimmed as their heading, tasks without
  a proposal last; Done tasks dimmed, a click opens the task, Move to… works on task lines too;
  the list row counts tasks and its progress covers both.

## Verify

- [ ] plan a task, a proposal without a task, and move a change in the Milestones view; each shows at once
