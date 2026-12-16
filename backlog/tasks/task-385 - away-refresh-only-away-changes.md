---
id: TASK-385
title: 'away: away-refresh takes only away-* proposals'
status: To Do
assignee: []
created_date: '2026-12-16'
labels:
  - project:away
milestone: release26
milestone_id: m-0
priority: medium
ordinal: 385000
---

## Description

Bug. On 2026-12-16 10:47 a resume run ran `make away-refresh`; it appended 34
proposals from other projects (`ops-*`, `purrage-*`, `zen-*`) and re-added
ticked away proposals to `away-tasks.md`. The agent reverted it.
Change: `away-loop-guard` (approved), "Task 385"; script `tool/away-refresh.sh`
(openspec away-tasks-refresh).

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 away-refresh reads only openspec changes named away-*
- [ ] #2 A proposal whose boxes are already in away-tasks.md (ticked or not) is not added again
- [ ] #3 Test on a temp copy with a non-away change present: 0 lines added for it
<!-- AC:END -->
