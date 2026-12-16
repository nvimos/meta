---
id: TASK-394
title: 'harness: specify graceful wrap-up signal near a limit'
status: To Do
assignee: []
created_date: '2026-12-16'
labels:
  - agents
  - harness
milestone: harness
milestone_id: m-1
priority: medium
ordinal: 394000
---

## Description

Change: harness-state-machine, item 4. Spec only. Near an effort, cost or time
limit (e.g. 3% left) the harness signals the agent to wrap up and save its
progress, so hours of work and tokens are not lost. A limit reached sets the
blocked flag. Channel first: a file the agent checks from time to time; socket,
pipe or agent CLI hooks later.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 When the signal is sent is specified (threshold per limit)
- [ ] #2 The file channel is specified; socket, pipe and hooks listed as later
- [ ] #3 What "save progress" means for an agent is specified
<!-- AC:END -->
