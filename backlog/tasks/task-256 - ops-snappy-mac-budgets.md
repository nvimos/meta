---
id: TASK-256
title: 'ops: stricter snappy budgets on the Mac, which is faster than the Windows machine'
status: Done
assignee: []
created_date: '2026-12-03'
labels:
  - project:ops
  - performance
  - macos
milestone: Q1 2027
milestone_id: m-3
dependencies:
  - TASK-255
ordinal: 256000
priority: low
---

## Description

Part of the OpenSpec change `ops-mac-runner`. Moved from release26 to Q1 2027 (2026-12-04): the
Mac is no longer available, and the app is already snappy on an M1, so it is not urgent.

The target for snappiness (the user, 2026-12-04): Ops is usable on a CPU from about 2018. The
budgets aim at that class of machine, not at the M1.

The Mac runner (an M1 Pro) is much faster than the Windows machine, so a budget that passes on
Windows says little there. The aim: Ops stays snappy on hardware slower than the M1, so the Mac runs
the snappy checks with harsher limits.

- the times the snappy tests print get a per-machine scale (or a budget file per platform), harsher
  on the Mac; the widget counts stay the same everywhere (they don't depend on speed)
- a time over the Mac's budget fails there, not only 10x the limit as in the debug widget tests
- the first numbers come from `make mac-snappy` runs (`out/mac/`)

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 the snappy tests read their time budget per machine or platform; the Mac's is stricter
- [ ] #2 a run on the Mac fails when a time is over its budget
- [ ] #3 CLAUDE.md says where the budgets live and how to set them
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] `make mac-snappy` prints the Mac's budgets beside the times

## Closed

- Closed 2026-12-19: not tested, because there is no Mac available now (the user, 2026-12-19). Reopen when a Mac is back.
- The open boxes above were not proved and stay unticked.
