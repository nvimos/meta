---
id: TASK-315
title: 'away run opens a terminal window'
status: Done
assignee: []
labels:
  - project:away
  - windows
created_date: '2026-12-13'
dependencies: []
ordinal: 315000
priority: medium
---

Written by: Claude Code, 2026-12-13

## Description

The background process of `away run` was started with `DETACHED_PROCESS`, so it had no console and
Windows opened a visible one for `make`. It now uses `CREATE_NO_WINDOW`.

Fixed in `nvimos-away-team` commit `249bb90`.

## Verify

- [ ] `away run <id>` opens no window (not yet checked on screen)
