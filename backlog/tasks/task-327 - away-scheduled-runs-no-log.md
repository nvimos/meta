---
id: TASK-327
title: 'away: scheduled runs keep no log and fail without sh'
status: Needs Test
assignee: []
labels:
  - project:away
  - go
created_date: '2026-12-13'
dependencies: []
ordinal: 327000
priority: high
---

Written by: Claude Code, 2026-12-13

## Description

Jobs 91d9ad and 9b120e failed in a scheduled run and `away logs` had nothing.

- The scheduled task started `%TEMP%\away.exe`, a test build older than run logs.
- Task Scheduler's PATH has no `sh`, so make used cmd.exe and the recipes exited 2.

## Change

`openspec/changes/away-run-logs/`

## Acceptance

- A run started with Task Scheduler's PATH finds `sh` and writes a log.
- `away enable` refuses a binary in the temp folder.
- `away status` and `away logs` name the task's binary when it is another one.

## Done (2026-12-13)

Merged as `6c1e62a` (`PR-sched-logs`, rebased clean onto stacked-help
main; review muse-ember, verifiers Haiku pre-rebase + subq closer PASS —
flint quota-died mid-verification, evidence reused); installed
`v1.0.0-dev-g6c1e62a`.

Owner follow-up before this is fully closed on the real machine: run one
elevated `away enable` from the installed binary. The registered task
still executes `%TEMP%\away.exe` (verified 2026-12-13 21:xx); the new
binary refuses temp builds for future registrations but does not repoint
the existing task by itself.
