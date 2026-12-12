---
id: TASK-288
title: 'ops: extensive tests, run once or twice a year'
status: To Do
assignee: []
created_date: '2026-12-08'
labels:
  - project:ops
  - tests
dependencies: []
ordinal: 288000
priority: low
---

## Description

The user, 2026-12-08: the check of saved git answers against real git (NVIMOS_GIT_TAPES=verify) belongs to extensive tests that run once or twice a year or when git changes, not to every CI run. No such set exists yet: say what is in it and how it is started (a new Makefile target needs the user's word).

The recordings are from the git of that day; a newer git was seen to answer differently.
