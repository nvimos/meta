---
id: TASK-318
title: 'away list -v shows how often a job was aborted'
status: To Do
assignee: []
labels:
  - project:away
  - go
  - cli
created_date: '2026-12-13'
dependencies: [TASK-317]
ordinal: 318000
priority: medium
---

Written by: Claude Code, 2026-12-13

## Description

Count aborted runs in the job record and show an `aborted` line (times, last time, cause) in
`away list -v` and `list --json`. No new state or listing. Adds fields to the frozen
`internal/job` (owner request).

## Change

`openspec/changes/away-terminate/` (section "Abort count")
