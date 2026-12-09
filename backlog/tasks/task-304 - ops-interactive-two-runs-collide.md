---
id: TASK-304
title: 'ops interactive: two runs on one desktop collide, and a run does not say so'
status: To Do
assignee: []
created_date: '2026-12-09'
labels:
  - ops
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
- [ ] #1 a run takes a machine-wide lock (a named mutex) and a second run waits for it, up to a limit, saying who holds it
- [ ] #2 a case that fails to reach its first mode says, in its verdict, when another run holds the desktop
- [ ] #3 the lock is released when the run is killed
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] start two runs at once from two checkouts: the second waits, then runs, and both report verified
