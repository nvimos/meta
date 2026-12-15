---
id: TASK-332
title: 'away: find tools in known locations when PATH misses them'
status: To Do
assignee: []
labels:
  - project:away
  - go
  - windows
created_date: '2026-12-13'
dependencies: [TASK-327]
ordinal: 332000
priority: high
---

Written by: Muse Ember 1.1 Free (OpenCode), 2026-12-13

## Description

Generalize TASK-327's one-off fix. Today `runner.withPOSIXShell` probes
PATH for `git.exe` and falls back to `%ProgramFiles%\Git\usr\bin` only —
missing per-user Git, portable installs, and every non-Git location, and
it only ever locates `sh`. The owner's machines keep tools in places like
`C:\tools\Shuttlecraft\usr\bin` and `A:\bin`, which a scheduled run's
registry PATH may not contain.

Add one resolver used by the runner (and by `add`'s make resolution):
for each tool away needs — `sh`, `make`, `pwsh`/`powershell`, `cmd` —
search (1) the config file's list (TASK-333; entries there are user
overrides), (2) `PATH`, (3) built-in known locations, first existing
executable wins. Built-in Windows defaults:

- `sh` / `make`: `%ProgramFiles%\Git\usr\bin`,
  `%ProgramFiles(x86)%\Git\usr\bin`, `%LOCALAPPDATA%\Programs\Git\usr\bin`,
  `C:\tools\Shuttlecraft\usr\bin`, `A:\bin` (`%...%` expanded at lookup
  time from the run's environment, never baked at build time).
- `pwsh`: `C:\Program Files\PowerShell\7\pwsh.exe`,
  `%LOCALAPPDATA%\Microsoft\WindowsApps\pwsh.exe`.
- `powershell`: `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`.
- `cmd`: `%SystemRoot%\System32\cmd.exe`.

Locating pwsh/cmd does **not** make them recipe shells (see the proposal's
"Why `sh` stays the recipe shell"): `sh` remains the POSIX default,
a Makefile's own `SHELL :=` choice is respected, and pwsh/cmd entries
serve Makefiles/tools that invoke them explicitly.

Non-Windows: built-in lists are empty; PATH + config still apply (D30).

## Verify

- [ ] Resolver unit tests with injected probes: PATH hit wins over
      built-ins; config entry wins over PATH; per-user Git and
      Shuttlecraft-style locations are found when PATH lacks `sh`;
      `%ProgramFiles(x86)%` expansion from a fake env; no hit anywhere
      returns the original PATH behaviour unchanged (make's own error).
- [ ] Scheduled-context proof (flint verifier): registry PATH with no
      `sh` (Git `cmd` folder only, moved/off PATH) still runs a POSIX
      recipe through a located `sh`; interactive PATH unchanged.
- [ ] `internal/job` frozen contract untouched; `go.mod` dependency-free.

## Change

`openspec/changes/away-config/` (proposal, "Resolution order" and
built-in list). Implementation may land before TASK-333's CLI with the
built-in lists only; the config tier slots in behind the same resolver.
