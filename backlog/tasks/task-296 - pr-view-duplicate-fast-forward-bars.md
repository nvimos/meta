---
id: TASK-296
title: 'ops: Pull request fails to draw with base equal to head and behind'
status: To Do
assignee: []
created_date: '2026-12-08'
labels:
  - ops
  - frontend
  - bug
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 296000
priority: medium
---

## Description

Found 2026-12-08 while building `ops-ask-before-losing-work`, not fixed.

In Pull request, when base and head are the same branch and it is behind its upstream, two
fast-forward bars get the same widget key and the view fails to build ("Duplicate keys").

## Acceptance Criteria

- [ ] with base and head on the same branch that is behind, the view draws, with one fast-forward bar
- [ ] a test covers that case
