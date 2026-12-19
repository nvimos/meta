---
id: TASK-128
title: 'terminal mode leaks into oil'
status: Needs Test
assignee: []
created_date: '2026-11-12'
labels:
  - terminal
  - issue
  - project:nvim-config
dependencies: []
ordinal: 128000
---

## Description

terminal: a tab opened from a terminal window left oil in insert mode; <F3> typed into the top entry. Commits: config daeaf4c.

## Acceptance Criteria

- [x] #1 lua/genja/ext/term.lua: terminal-mode autocmd checks after the command (vim.schedule) that the terminal is still current

## Verify

- [ ] test: from a running terminal, <leader>et: oil in normal mode, <F3> opens mylunsj
- [ ] test: jumping into a terminal window still starts terminal mode

## Notes

- 2026-12-19 run `20261219T140136Z` (TASK-400): terminal-mode leak boxes
  left open. They need a running terminal job and a window transition; the
  autocmd fix in `lua/genja/ext/term.lua` is already in place. No headless
  proof added.
