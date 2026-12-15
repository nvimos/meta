---
id: TASK-358
title: 'away scenario sim: scripted fake make per target'
status: To Do
assignee: []
created_date: '2026-12-15'
labels:
  - project:away
dependencies:
  - TASK-357
ordinal: 358000
milestone: release26
milestone_id: m-0
priority: medium
---

## Description

openspec change `away-scenario-sim`, task 2. A fake make for the harness:
per target a list of (output, exit) answers, one per call; records calls
with their vars. Serves add-time checks and runs.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Per-target scripted outputs and exit codes, consumed in order
- [ ] #2 Calls recorded (target, vars) for `expect`
<!-- AC:END -->
