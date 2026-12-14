---
id: TASK-317
title: 'away terminate, abort logging, terminate before make install'
status: Needs Test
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

## Done (2026-12-14)

Merged as `af910f2` (second parent `10f278f`) — OP rulings D55/D56/D59
implemented: per-job `away stop <id>` and all-process `away terminate`,
exit 130 (Ctrl-C) / 143 (named-event abort), 33 s graceful deadline,
Job Object tree kill, aborted run-log body + footer + `away.log` event,
deliberate-only `aborts` plus per-cause routine-suspension counters, and
`make install` disable → terminate rounds → move-fallback → re-enable.
Review deepseek-v4-pro VERDICT merge; verifier glm-5.4 PASS 5/5; PM fixed
both review minors. Main re-verified with `go vet ./...` + `go test ./...`.
Follow-ups recorded in `away-tasks.md`: install deferred until main's
uncommitted WIP lands; install re-enables an already-disabled task.
