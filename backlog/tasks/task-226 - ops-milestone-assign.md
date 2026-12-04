---
id: TASK-226
title: 'ops milestone assign: plan tasks and proposals for milestones by hand'
status: Needs Test
assignee: []
created_date: '2026-11-28'
labels:
  - ops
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

## Verify

- [ ] plan a task, a proposal without a task, and move a change in the Milestones view; each shows at once
