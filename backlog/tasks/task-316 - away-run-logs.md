---
id: TASK-316
title: 'away keeps the output of every run'
status: In Progress
assignee: []
labels:
  - project:away
  - go
  - cli
created_date: '2026-12-13'
dependencies: []
ordinal: 316000
priority: medium
---

Written by: Claude Code, 2026-12-13

## Description

`away logs <id>` shows nothing because run output is never saved. Save it for every run, keep up
to 6942 files per job, add `away logs --prune --keep N`.

## Change

`openspec/changes/away-run-logs/`
