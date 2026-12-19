---
id: TASK-417
title: 'away team: no-flashing-terms (stop transient console windows in probe scripts)'
status: Needs Test
assignee: []
created_date: '2026-12-19'
labels:
  - project:away
  - windows
  - probe
  - ui
dependencies: []
ordinal: 417000
priority: medium
---

## Description

The interactive probe scripts in the away-team workspaces (add-checker, bloch-review, blow-review,
hook-ui-only, info-recent-runs, merge-3, run-wait-out, tick-skip) launch helper processes with
`Start-Process` without `-NoNewWindow`, so each one briefly flashes a console/window before it
disappears. The same happens when `pwsh` itself is launched from a non-console parent (GUI
launcher, task runner, double-click).

Places:
- `tool/probe/interactive/run.ps1`: `Start-Process $boxExe ...`, `Start-Process $ahk ...`,
  `Start-Process $hookExe ...`, and `Start-Process "C:\Windows\System32\notepad.exe"` in
  `Start-FreshNotepad`.
- `tool/agents-up.sh`: per-agent `pwsh -command ...`.
- Makefiles: `pwsh -NoProfile -ExecutionPolicy Bypass -File tool/probe/interactive/run.ps1 ...`.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 helper processes that do not need a visible window are started with `-NoNewWindow`
- [ ] #2 probe runs started from a GUI parent do not flash a terminal
- [ ] #3 probe behaviour is unchanged (windows that must be visible, e.g. Notepad, stay visible)
<!-- AC:END -->

## Notes

Suggested proposal: `ops-away-probe-no-window-flash` (or attach to an existing away-team proposal
such as the probe/interactive test harness change). This is a tooling-only fix; no app code.