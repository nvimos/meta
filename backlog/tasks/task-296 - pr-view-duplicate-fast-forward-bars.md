---
id: TASK-296
title: 'ops: Pull request fails to draw with base equal to head and behind'
status: Needs Test
assignee: []
created_date: '2026-12-08'
labels:
  - project:ops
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

- [x] with base and head on the same branch that is behind, the view draws, with one fast-forward bar
- [x] a test covers that case

## Notes

- 2026-12-22: built in Ops `9f0dcb5`. `test/pr_remote_test.dart` passes: "the view draws base and head on the same
  behind branch with one fast-forward bar" and "base and head on the same branch behind mention it once".
