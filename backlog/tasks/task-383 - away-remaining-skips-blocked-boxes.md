---
id: TASK-383
title: 'away: away-remaining does not count blocked or deferred boxes'
status: To Do
assignee: []
created_date: '2026-12-16'
labels:
  - project:away
milestone: release26
milestone_id: m-0
priority: high
ordinal: 383000
---

## Description

Change: `away-loop-guard` (openspec/changes/away-loop-guard, approved).
Job 3g looped 535 runs because `make away-remaining` counted TASK-344 (Q1 2027,
waiting on a Project Director decision) while the resume prompt forbids working
on it. The count must reach 0 when nothing is actionable.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A box can be marked blocked in away-tasks.md (format chosen and documented)
- [ ] #2 away-remaining skips blocked boxes and boxes whose milestone is after the active one
- [ ] #3 With only TASK-344 open, away-remaining prints remaining work = no [count=0]
- [ ] #4 Test with a temp away-tasks.md
<!-- AC:END -->
