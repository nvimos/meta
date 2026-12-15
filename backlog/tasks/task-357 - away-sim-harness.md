---
id: TASK-357
title: 'away scenario sim: harness (store, in-process cli, tick step, fake clock)'
status: To Do
assignee: []
created_date: '2026-12-15'
labels:
  - project:away
dependencies: []
ordinal: 357000
milestone: release26
milestone_id: m-0
priority: medium
---

## Description

openspec change `away-scenario-sim`, task 1. Test-only harness: one temp
store, cli commands called in-process, a `tick` step running `tick.Run`,
fake clock, fake idle and power. Steps and `expect` checks as plain Go.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A scenario of `add` + `tick` + `expect` runs in under 1 s
- [ ] #2 No process, sleep, real LOCALAPPDATA or Task Scheduler
<!-- AC:END -->
