---
id: TASK-317
title: 'away terminate, abort logging, terminate before make install'
status: In Progress
assignee: []
labels:
  - project:away
  - go
  - windows
created_date: '2026-12-13'
dependencies: [TASK-316]
ordinal: 317000
priority: medium
---

Written by: Claude Code, 2026-12-13

## Description

`away terminate` asks running away processes to stop; they log what they were doing and flush the
run log. `make install` runs it first.

## Change

`openspec/changes/away-terminate/`
