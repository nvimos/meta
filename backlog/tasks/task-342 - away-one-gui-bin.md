---
id: TASK-342
title: "one GUI-subsystem away.exe: fold hidden launcher back in and attach console/std handles"
status: Done
assignee: []
labels:
  - project:away
  - go
  - cli
  - sched
created_date: '2026-12-15'
milestone: away core stable
milestone_id: m-5
dependencies: [TASK-343]
ordinal: 342000
priority: high
---

Written by: PM session (OpenCode), 2026-12-15

## Description

Fold `away-tick-hidden.exe` back into `away.exe` by building `away.exe` as a Windows
GUI-subsystem binary (`-H=windowsgui`) so Task Scheduler starts it with no console
window, while normal CLI use still works (terminal stdin/stdout/stderr, pipes/redirects,
NUL, interactive prompts, Ctrl-C, exit codes, background `away run` child, tests).

- On startup attach parent console or allocate one only when needed; preserve existing
  redirected std handles before AttachConsole overwrites them; reopen CONIN$/CONOUT$
  only for missing handles; do not attach/allocate for `tick-all` (stay windowless).
- Remove cmd/away-tick-hidden and launcher build/install/check; scheduled task action
  runs `away.exe tick-all` directly (GUI subsystem -> no console).
- Update `internal/sched` script/status/unwrapping, Makefile build/install/clean,
  .gitignore, spec §8/§3/help, tests.
- Research first (haiku + tavily findings); test extensively in worktree: go vet, full
  go test ./..., slow tests, real binary probes (console, pipes, redirects, NUL, stdin,
  Ctrl-C, tick-all hidden, background run, task script/readback).
- Worktree `../nvimos-away-team.ws/one-gui-bin+tick`, branch `PR-one-gui-bin-tick`.
  Builder does not run live `away enable` or `make install`.
