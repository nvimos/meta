---
id: TASK-362
title: 'away idle: fast hook callback (openspec away-hook-callback-fast)'
status: To Do
assignee: []
created_date: '2026-12-15'
labels:
  - project:away
dependencies: []
ordinal: 362000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

Implement openspec change `away-hook-callback-fast` (approved 2026-12-15):
hook callback only stores an atomic timestamp and calls CallNextHookEx; hook
thread only pumps messages; measure callback latency before/after.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Callback allocation- and lock-free; watchdog/logging off the hook thread
- [ ] #2 Probe measures p50/p99 latency; p99 under 1 ms
<!-- AC:END -->
