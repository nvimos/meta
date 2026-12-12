---
id: TASK-312
title: 'away team: probe-admitted Windows job queue'
status: To Do
assignee: []
created_date: '2026-12-12'
labels:
  - project:away
  - go
  - windows
  - agents
dependencies: []
ordinal: 312000
priority: medium
---

## Description

Build `away.exe`, a Go CLI for Windows 11 that accepts Makefile jobs by probe, stores them, and runs
them unattended when the machine is idle, on AC or above the battery floor, and the user is away.
Stops on a stall, a failure, a cancel or unsafe conditions.

Proposal: `openspec/changes/away-team/`.
Spec: `nvimos-away-team/away-spec.md`.
Brief and ownership: `nvimos-away-team/initial-prompt.md`.
Agent board: `nvimos-away-team/agent-swarm.md`.

## Steps

- [ ] 1.1 freeze the shared contract (`internal/job` and the interfaces)
- [ ] 1.2 foundation: paths, Makefile scan, store, ids
- [ ] 1.3 execution: probe, runner, process tree, snapshot guard
- [ ] 1.4 CLI: commands, duration and cancel parsers
- [ ] 1.5 scheduler: tick loop, `away-tick` task XML, enable/disable/status
- [ ] 1.6 power and input: battery, sleep, hooks, activity grace, `ui.lock`
- [ ] 1.7 logging: rotation, tick heartbeat, decision context

## Change

`openspec/changes/away-team/`

## Verify

Owner-gated. Section 12 of the spec, plus crash recovery and corrupt-store recovery.

- [ ] injected flags (keyboard, mouse), hook interaction
- [ ] probe contract yes/no/missing/slow
- [ ] process-tree kill on cap and stop
- [ ] activity grace under and over 5 minutes
- [ ] battery thresholds at 29/30/31/32 percent
- [ ] task creation, disable, status
- [ ] cancel selection parser, timeout path
- [ ] tick killed mid-run; corrupt `jobs.json`
