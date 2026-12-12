---
id: TASK-304
title: 'ops interactive: two runs on one desktop collide, and a run does not say so'
status: Needs Test
assignee: []
created_date: '2026-12-09'
labels:
  - project:ops
  - testing
  - verification
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 304000
priority: medium
---

## Description

Two `make test-interactive` runs from different checkouts at the same time (2026-12-09: the
TASK-298 branch and the `PR-ti4-by-sonnet-*` branches) share one keyboard and one foreground window.
Seen: `focus 'tasks' not reached (status mode='pullRequest' focus='shell')`, and `ops.exe exited
(code -1) before a window`; both cases passed when run again alone. Each run has its own app,
APPDATA and status files, so only the keyboard and the foreground collide.

Proposal `ops-interactive-own-session` (own desktop session) is the full answer. Until then the
runner can refuse to start while another run is going and say so, instead of failing a case with a
message about a mode.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 a run takes a machine-wide lock (a named mutex) and a second run waits for it, up to a limit, saying who holds it
- [x] #2 a case that fails to reach its first mode says, in its verdict, when another run holds the desktop
  - for a runner without the lock (an older checkout): the failure message names another run on the
    machine; the hint also shows for a run that is only waiting, so it can be wrong
- [x] #3 the lock is released when the run is killed
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] start two runs at once from two checkouts: the second waits, then runs, and both report verified
  - 2026-12-09 (Ops branch `PR-ti5-sonnet-task-304`; not merged): two runs of `verify-key-tokens`
    started 4 s apart from one checkout: the second printed who held the desktop, waited, and both
    verified. From two checkouts not tried. Without a window: a waiter after a normal and a killed
    holder, and a waiter giving up after its limit
