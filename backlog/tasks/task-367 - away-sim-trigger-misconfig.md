---
id: TASK-367
title: 'away scenario sim: tick trigger misconfigured'
status: To Do
assignee: []
created_date: '2026-12-15'
labels:
  - project:away
dependencies:
  - TASK-358
ordinal: 367000
milestone: release26
milestone_id: m-0
priority: medium
---

## Description

openspec change `away-scenario-sim`, task 8, scenario 11. The task exists
and its exe is fine, but the tick event is wrong: disabled, interval
differs from config (seen: enable set 15m, config 5m), wrong args, or
registered for another user.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Sim covers disabled, wrong interval, wrong args, wrong user
- [ ] #2 Each case gives a warning in `away list` / `away info`
- [ ] #3 Jobs that go unticked longer than the interval are flagged
<!-- AC:END -->
