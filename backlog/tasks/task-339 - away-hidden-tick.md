---
id: TASK-339
title: "scheduled tick-all must run completely hidden (no visible terminal)"
status: Done
assignee: []
labels:
  - project:away
  - go
  - sched
created_date: '2026-12-14'
dependencies: []
ordinal: 339000
priority: high
---

Written by: PM session (OpenCode), 2026-12-14

## Description

The scheduled task `away-tick-<user>` runs `away.exe tick-all` directly; Windows
occasionally shows a console window. The task must run completely in the background
with no visible window.

Fix in the scheduled task registration (`internal/sched`), e.g. hidden launcher/wrapper
or hidden action, so a logon/periodic trigger never shows a window. `away enable` must
refresh the existing task; `away status` should stay accurate. Add/update tests for the
generated script (presence only; tests/vet paused). No `make install` by the builder.
Lane `PR-hidden-tick`, worktree `../nvimos-away-team.ws/hidden-tick`.
