---
id: TASK-109
title: 'terminal, shells and sessions'
status: Needs Test
assignee: []
created_date: '2026-10-25'
labels:
  - project:nvim-config
  - terminal
  - from-config
dependencies: []
ordinal: 109000
---

## Description

Finished work on terminal, shells and sessions, 2026-10-25 .. 2026-10-31: solved issues and done ideas from the config's
`todo-issue/` and `todo-done/`, one step each. The files, with their sub-steps and commits, are in
`legacy/nvim-config/`.

Built; the Verify list holds the hand tests the issue files left open.

- Guides (how it works, how to try it):
  - `backlog/docs/doc-41 - guide-session-marker-toggle.md`: Claude session marker: switch it off, and markers in text files

## Acceptance Criteria

- [x] #1 floaterm: `:PwshFterm` (2026-10-25; `solved-26.10.25-07.40-pwsh-fterm.md`)
- [x] #2 term: terminal-mode cursor and clipboard paste (2026-10-25; `solved-26.10.25-07.40-term-cursor-paste.md`)
- [x] #3 ws: drafts for a frameless nvim-qt window only when maximized (2026-10-26; `solved-26.10.26-23.48-frameless-drafts.md`)
- [x] #4 opt-term: set_shape() with no name warns instead of erroring (2026-10-26; `solved-26.10.26-23.48-term-shape.md`)
- [x] #5 term: scrolloff 0 in terminal windows (2026-10-28; `solved-26.10.28-23.12-term-scrolloff.md`)
- [x] #6 terminal: mode on enter, window keys, float toggle, sessions with idle shells (2026-10-29; `solved-26.10.29-20.56-terminal-keys.md`)
- [x] #7 terminal: bare :terminal opens pwsh on Windows, bash on Linux (2026-10-31; `solved-26.10.31-06.21-terminal-shell.md`)
- [x] #8 sessions: save: dropped idle shells (2026-10-31; `solved-26.10.31-20.02-session-shells.md`)
- [x] #9 term: <S-Insert> ran each pasted line in pwsh (2026-10-31; `solved-26.10.31-20.02-term-paste.md`)
- [x] #10 terminal cursor: hollow box (unresolved, lua/genja/opt-term.lua) (undated; `ideas-48-terminal-cursor.md`)

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] test: `:PwshFterm`, `exit` closes it (`solved-26.10.25-07.40-pwsh-fterm.md`)
- [x] test: `:terminal`, insert: steady bar in orange; `:TermCursorShape block` (`solved-26.10.25-07.40-term-cursor-paste.md`)
- [ ] test: copy two lines, `<S-Insert>` in a pwsh terminal: pasted, not run line by line (`solved-26.10.25-07.40-term-cursor-paste.md`)
- [ ] 48. hollow box cursor, blink set by the app in the terminal (todo-ideas.md) (`solved-26.10.25-07.40-term-cursor-paste.md`)
- [ ] pick one and move it into ginit.vim, or drop both (`solved-26.10.26-23.48-frameless-drafts.md`)
- [x] test: `:TermCursorShape` without an argument: one warning (`solved-26.10.26-23.48-term-shape.md`)
- [ ] test: :setlocal scrolloff? in a claude terminal shows 0; wheel scrolling in insert mode (`solved-26.10.28-23.12-term-scrolloff.md`)
- [x] test: <C-`> toggles the generic floaterm; <M-`> leaves a terminal (`solved-26.10.29-20.56-terminal-keys.md`)
- [x] test: save: with an idle shell and a running claude, then :source ~/tmp/viss (`solved-26.10.29-20.56-terminal-keys.md`)
- [x] test: `:term`, `:vert term`, `:tab te` open pwsh; `:term dir` still runs in cmd (`solved-26.10.31-06.21-terminal-shell.md`)
- [x] test: `:g` quits, `:g/x/d` runs; `make test D=unsaved` in tests/ (`solved-26.10.31-06.21-terminal-shell.md`)
- [ ] test: on Linux `:term` opens bash, not zsh (`solved-26.10.31-06.21-terminal-shell.md`)
- [x] test: `save:` with an idle pwsh terminal, restore brings it back (`solved-26.10.31-06.21-terminal-shell.md`)
- [x] vim.cmd('terminal') and mapped :term still use 'shell' (`solved-26.10.31-06.21-terminal-shell.md`)
- [ ] restore the shell's current dir; which other terminals to save (todo-ideas.md) (`solved-26.10.31-20.02-session-shells.md`)

## Notes

- 2026-12-19 run `20261219T153401Z` (TASK-403, lane `tests-terminal`, branch
  `PR-tests-terminal`, commit `2969c70`):
  - proved headless by `tests/terminal/` and `tests/claudefterm`:
    - steady terminal cursor in the StatusLine color, block/bar cycle ->
      `test_term.lua` `the terminal cursor is steady and in the StatusLine
      color`, `TermCursorShape: bar and block, the other modes stay`
    - `:TermCursorShape` without an argument warns once -> `TermCursorShape:
      no argument or an unknown shape warns once, the cursor stays` (was E471;
      fixed to `nargs = '?'`)
    - `:term`, `:vert term`, `:tab te` open pwsh and `:term dir` is left as
      typed -> the `bare_terminal:` cases and `typing :te<CR> opens a terminal
      with the shell`; `vim.cmd('terminal')` keeps 'shell' -> same case
    - `:PwshFterm` opens a pwsh floaterm -> `:PwshFterm opens a pwsh floaterm`
    - scrolloff 0 in a terminal and in a claude terminal -> `a terminal window:
      scrolloff 0, terminal mode on enter`, claudefterm `the claude terminal
      window has scrolloff 0`
    - toggle the generic floaterm, leave a terminal -> `toggle_float: ...`, the
      3 `jump_out:` cases, `the terminal keys ... are mapped`
    - save with an idle shell and a running claude, then source -> claudefterm
      `session: ...`; idle shell save/restore -> `test_session.lua` `save:` and
      `restore:` cases
    - `:g` quits, `:g/x/d` runs; `make test D=unsaved` -> existing
      `tests/unsaved` cases (`g alone quits like :q`, `:g/pat/ and :g! stay
      :global`); run 27 cases, Fails (0)
  - left open with reasons:
    - hollow box cursor, blink set by the app: needs a real terminal app and
      eyes (TASK-67)
    - pick one and move it into ginit.vim, or drop both: frameless GUI drafts,
      ginit.vim
    - wheel scrolling in insert mode: needs eyes (scrolloff 0 is proved;
      TASK-67)
    - `:PwshFterm`, `exit` closes it: the floaterm opens and runs, but the
      window did not close headless within 10 s
    - copy two lines, `<S-Insert>` in a pwsh terminal: a GUI/terminal paste
      event; terminal mode has no such mapping (empty `nvim_get_keymap('t')`)
      and the paste into the job is not observable headless
    - on Linux `:term` opens bash, not zsh: this run is Windows; TASK-406
      reruns in WSL
    - restore the shell's current dir; which other terminals to save: not
      built (TASK-83)
  - #10 names `lua/genja/opt-term.lua`, which no longer exists; the cursor code
    is `lua/genja/ext/term.lua`. Box text left as is.
