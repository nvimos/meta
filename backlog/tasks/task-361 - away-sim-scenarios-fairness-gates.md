---
id: TASK-361
title: 'away scenario sim: --ui fairness and gates mid-tick'
status: To Do
assignee: []
created_date: '2026-12-15'
labels:
  - project:away
dependencies:
  - TASK-358
ordinal: 361000
milestone: release26
milestone_id: m-0
priority: medium
---

## Description

openspec change `away-scenario-sim`, task 5. Scenarios 7-8, then check the
whole set stays within the default suite budget.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 --ui and plain jobs both progress across ticks; skips logged
- [ ] #2 Idle or power gate closing mid-tick stops the pass, job resumes later
- [ ] #3 Whole scenario set under 3 s in `go test ./...`
<!-- AC:END -->
