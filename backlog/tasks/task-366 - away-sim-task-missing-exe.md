---
id: TASK-366
title: 'away scenario sim: scheduled task runs a missing exe'
status: To Do
assignee: []
created_date: '2026-12-15'
labels:
  - project:away
dependencies:
  - TASK-358
ordinal: 366000
milestone: release26
milestone_id: m-0
priority: high
---

## Description

openspec change `away-scenario-sim`, task 7, scenario 10. Seen 2026-12-15:
the task still ran the removed `away-tick-hidden.exe`, every run failed
with 0x80070002 and no ticks ran for 1.5 h. The fake scheduler models the
registered action; the fix itself is TASK-365.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Sim registers an action whose exe does not exist
- [ ] #2 `away list` and `away info` warn that the task cannot start
- [ ] #3 Install/enable path repairs it (with TASK-365)
<!-- AC:END -->
