---
id: TASK-360
title: 'away scenario sim: re-add, cancel/resume, remove between ticks'
status: To Do
assignee: []
created_date: '2026-12-15'
labels:
  - project:away
dependencies:
  - TASK-358
ordinal: 360000
milestone: release26
milestone_id: m-0
priority: medium
---

## Description

openspec change `away-scenario-sim`, task 4. Scenarios 4-6.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Re-add with new vars/checker between ticks: next run uses them
- [ ] #2 Cancel then resume: no run while cancelled, runs after resume
- [ ] #3 Remove between ticks: never runs again, logs kept
<!-- AC:END -->
