---
id: TASK-343
title: "redo hidden scheduled tick without VBScript (PowerShell or Go syscall launcher)"
status: Done
assignee: []
labels:
  - project:away
  - go
  - sched
created_date: '2026-12-14'
milestone: away core stable
milestone_id: m-5
dependencies: [TASK-339]
ordinal: 343000
priority: high
---

Written by: PM session (OpenCode), 2026-12-14

## Description

TASK-339 solved the hidden scheduled tick with a generated VBScript + wscript.exe
wrapper. Project Director rejects VBScript ("crazy idea"): redo it.

Options to evaluate and pick the cleanest reliable one:
- default Windows 11 PowerShell hidden launch (no flash), or
- better: direct Win32 syscalls from Go (`CreateProcess` with `CREATE_NO_WINDOW` /
  `STARTUPINFO` SW_HIDE, or a GUI-subsystem Go launcher) so the scheduled task starts
  `away tick-all` with no console ever created.

Requirements:
- No VBScript/wscript wrapper; remove the `away-tick-hidden.vbs` generation/cleanup.
- Scheduled task action must launch `away tick-all` fully hidden (zero flash), still in
  the user session (idle hooks/stay-awake unchanged).
- `away enable` (plain + elevated) registers/refreshes the task; `away status`/exe
  unwrapping stays accurate; legacy direct actions handled safely.
- Update spec §8, status/help if needed, tests (presence/shape; no layout snapshots).
  Tests/vet paused: go build + gofmt + temp probes only; do not touch live scheduled task
  or run `away enable`/`make install`. PD runs enable + install after merge.
Lane `PR-hidden-tick-go`, worktree `../nvimos-away-team.ws/hidden-tick-go`.
