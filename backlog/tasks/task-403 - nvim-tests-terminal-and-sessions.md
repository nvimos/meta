---
id: TASK-403
title: 'nvim tests: terminal, shells and sessions'
status: Needs Test
assignee: []
created_date: '2026-12-19'
labels:
  - project:nvim-config
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 403000
---

## Description

Change: `release26-final-spring` (openspec/changes/release26-final-spring).
Source tasks (their Needs Test / Verify boxes): TASK-109, TASK-83, TASK-98.

Tests are mini.test files under `tests/<area>/test_*.lua` in the nvim config (`C:/Users/jazzo/AppData/Local/nvim`), run headless with `make D=<area>` in `tests/` (see `tests/Makefile`, `tests/minimal_init.lua`). Drive the real behaviour: load the config, feed keys with `vim.api.nvim_feedkeys` / `nvim_input`, call the command, then assert on buffers, options, keymaps, highlight groups or diagnostics. No window and no human. Work in a lane worktree `../nvim.ws/<lane>` on `PR-<lane>`. Area: terminal buffers and shell choice, session save and restore with the shell directory, the claudefterm helper. Extend `tests/claudefterm`. Wheel jitter (TASK-67) needs eyes: leave it open.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 every automatable box of the source tasks is proved by a headless test, listed in the task's notes with the box it proves
- [x] #2 the new tests pass in `tests/` (`make D=<area>`) and are not flagged slow unless they must be; no fixture or process is left behind
- [x] #3 boxes that need eyes, hardware or another machine stay open, each with one line saying why; source task notes updated, status unchanged (only the user sets Done)
<!-- AC:END -->

## Notes

- 2026-12-19 run `20261219T153401Z`, lane `tests-terminal`, branch `PR-tests-terminal`,
  worktree `../nvim.ws/tests-terminal` from `v2026` `8121496`; commits `ddbcb41`
  (two real faults in `lua/genja/ext/term.lua`), `2969c70` (tests). Review
  `beam-contributor`: verdict fix first; 4 of its findings fixed in `2969c70`
  (settle after `:te<CR>`, count saved terminal entries instead of only paths,
  temp fixture cleanup, poll terminal mode instead of fixed sleeps); the rest
  were pre-existing or outside this branch (paste case env gating, scrolloff
  window loop, trailers of an old base commit). `iceman-contributor-free` failed
  twice with a protocol error (`reasoning_details`).
- Tests in `tests/` of the lane: `make D=terminal` -> 24 cases,
  `Fails (0) and Notes (0)`, no case slow; `make D=claudefterm` -> 16 cases,
  `Fails (0) and Notes (1)` (existing: terminal output does not reach the
  buffer headless on Windows); `make D=unsaved` -> 27 cases, Fails (0).
- Real faults fixed in `term.lua`: `has_children()` keyed on sysname
  `Windows_NT`, but this MSYS nvim reports `MINGW32_NT-10.0`, so every shell
  looked busy and sessions dropped idle shells; `:TermCursorShape` had
  `nargs = 1`, so no argument was E471 instead of the documented warning.
- TASK-109 Verify boxes proved by headless tests (TASK-109 notes name each
  test): steady terminal cursor in the StatusLine color and block/bar cycle;
  `:TermCursorShape` with no argument warns once; `:term`, `:vert term`,
  `:tab te` expand to the shell and `:term dir` does not; `vim.cmd('terminal')`
  keeps `shell`; `:PwshFterm` opens a pwsh floaterm; scrolloff 0 in terminal and
  claude windows; generic floaterm toggle and leaving a terminal; session save
  with an idle shell (and a running terminal, claude included) and restore of
  the idle shell in its start dir; `:g`/`:g/x/d` and `make D=unsaved` from the
  existing `tests/unsaved` cases.
- Left open with reasons (in TASK-109 notes): hollow-box cursor/app blink,
  frameless drafts, wheel scrolling in insert mode, `<S-Insert>` paste, Linux
  `:term` opens bash (TASK-406), restore the shell's current dir (TASK-83, not
  built), and `exit` closing `:PwshFterm` (did not reproduce headless).
- TASK-83 has no Verify boxes: note only, current-dir restore is not built.
  TASK-98 is Done with every Verify box ticked: two new claudefterm cases
  (scrolloff, session) add coverage, its status unchanged.
