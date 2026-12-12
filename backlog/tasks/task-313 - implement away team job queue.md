---
id: TASK-313
title: 'implement away team job queue'
status: To Do
assignee: []
labels:
  - project:away
  - go
  - windows
  - cli
created_date: '2026-12-12'
dependencies: []
ordinal: 313000
priority: medium
---

Written by: opencode/muse-ember-1.1-free, 2026-12-12

## Description

Build `away.exe`, a Go CLI for Windows 11 that accepts Makefile jobs by probe, stores them, and runs
them unattended when the machine is idle, on AC or above the battery floor, and the user is away.
Stops on a stall, a failure, a block, a cancel or unsafe conditions.

Proposal: `openspec/changes/away-team/proposal.md` (tasks: `openspec/changes/away-team/tasks.md`).
Spec: `nvimos-away-team/away-spec.md`.
Brief and ownership: `nvimos-away-team/initial-prompt.md`.
Agent board: `nvimos-away-team/agent-swarm.md`.

## Steps

In the brief's build order (full list with acceptance checks in the proposal's `tasks.md`):
spike and freeze the shared contract, foundation, execution/runner, CLI + vertical slice,
tick/scheduler/power, then input+UI only if the spike passes (otherwise v1.1).

## Change

`openspec/changes/away-team/`

## Verify

Hands-on checks; live runs in section 12 of the spec are owner-gated.

- [ ] dummy-Makefile e2e through the built `away.exe`: probe -> accept -> run -> status line -> done
- [ ] `enable` creates the XML task (logon + periodic); `status` reports it; `disable` disables it
- [ ] battery decisions at 35% start / 30% stop hold in the table tests (29/30/31/32/35 and 255)
- [ ] a run that spawns a sleeping child is killed whole-tree on cap and on cancel
- [ ] `cancel -i` accepts `1-4` and reversed ranges, and `-t 5s` times out cancelling nothing
- [ ] corrupt `jobs.json` is quarantined and restored from `.bak`; the CLI still answers
- [ ] UI jobs run only if the spike passed; otherwise they stay deferred to v1.1 (box stays open)
