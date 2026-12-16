---
id: TASK-389
title: 'harness: specify configurable transitions and checks'
status: To Do
assignee: []
created_date: '2026-12-16'
labels:
  - agents
  - harness
milestone: harness
milestone_id: m-1
priority: medium
ordinal: 389000
---

## Description

Change: harness-state-machine, item 2. Spec only. Step order is configuration (e.g. build, review, test, review; several review rounds). Checks such as a real diff or green tests are per-transition settings.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Spec expresses build-review-test-review
- [ ] #2 Spec expresses several review rounds
- [ ] #3 Checks are per-transition settings
<!-- AC:END -->
