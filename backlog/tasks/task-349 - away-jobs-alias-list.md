---
id: TASK-349
title: 'away jobs: alias of away list'
status: To Do
assignee: []
created_date: '2026-12-15'
labels:
  - project:away
dependencies: []
ordinal: 349000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

`away jobs` is a synonym for `away list`: same flags, same output, same exit codes.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `away jobs [flags]` behaves exactly like `away list [flags]`
- [ ] #2 Help shows `jobs` as an alias of `list` at every help level
- [ ] #3 Shell completion offers `jobs`
- [ ] #4 `away-spec.md` §3 updated
<!-- AC:END -->
