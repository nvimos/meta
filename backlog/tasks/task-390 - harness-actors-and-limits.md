---
id: TASK-390
title: 'harness: specify actors and limits per state'
status: To Do
assignee: []
created_date: '2026-12-16'
labels:
  - agents
  - harness
milestone: harness
milestone_id: m-1
priority: medium
ordinal: 390000
---

## Description

Change: harness-state-machine, item 3. Spec only. No hard-coded actor: human, agent or automatic per state and gate. A verifying agent that ran the tests as a user would may update OpenSpec and Backlog.md. Effort, cost and time are limited.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Actors per state and gate come from configuration
- [ ] #2 A verifying agent may update OpenSpec and Backlog.md
- [ ] #3 Effort, cost and time limits specified (e.g. N attempts -> blocked)
<!-- AC:END -->
