---
id: TASK-220
title: 'paste-ai: -provider flag without a value'
status: Dropped
assignee: []
created_date: '2026-11-28'
labels:
  - project:nvim-config
  - genja-paste-ai.nvim
dependencies: []
ordinal: 220000
---

## Description

Suspected: `:PasteSearch -provider` with no name after it crashes the command. Not a bug:
`M.command()` leaves the provider nil, skips `set_provider()` and searches the current line with
the current provider, the fallback the fix would have added. A flag after it (`-provider -save`) is
taken as the name and gets the "unknown provider; known: ..." warning.
No change, no commit. Found while writing the READMEs, TASK-45.

## Acceptance Criteria

- [x] #1 headless check: `:PasteSearch -provider` throws no error and opens the current provider
  with the current line

## Verify

- [ ] test: `:PasteSearch -provider` on a line: the current provider opens with that line
