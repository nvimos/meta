---
id: TASK-326
title: 'away: default per-run cap of 3 hours'
status: Done
assignee: []
labels:
  - project:away
  - go
created_date: '2026-12-13'
dependencies: []
ordinal: 326000
priority: medium
---

Written by: Claude Code, 2026-12-13

## Description

Raise the default per-run cap from 20 minutes to 3 hours. Initial setting, to be refined.

## Change

`openspec/changes/agent-harness/` (section "Per-run cap")

## Done (2026-12-14)

The 3h cap from this task was explicitly temporary (D52). OP ruling D57
sets the default per-run cap to **45 minutes** instead. Merged as `d408990`
on the away repo: `defaultMaxRunSeconds = 45 * 60`, help text `default 45m`,
tests pin the literal 2700 s; reviewer subq VERDICT merge, verifier
gemini-4-argon PASS 4/4; installed `v1.0.0-dev-gd408990`. Existing jobs keep
their stored caps.
