---
id: TASK-352
title: 'away config: verb may come after the key; bare key means get'
status: To Do
assignee: []
created_date: '2026-12-15'
labels:
  - project:away
dependencies: []
ordinal: 352000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

These invocations must be equivalent:

- `away config set task.restart_every_minutes 5`
- `away config task.restart_every_minutes 5 set`

And these:

- `away config get task.restart_every_minutes`
- `away config task.restart_every_minutes get`
- `away config task.restart_every_minutes`

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Trailing `set` after key and value sets, same output and exit as `set` first
- [ ] #2 Trailing `get` and a bare key both get, same output as `get` first
- [ ] #3 Ambiguous or extra args are a usage error
- [ ] #4 `away-spec.md` §3 and help text updated
<!-- AC:END -->
