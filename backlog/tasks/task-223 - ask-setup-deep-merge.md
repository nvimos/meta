---
id: TASK-223
title: 'ask: setup() deep merge of opts'
status: Needs Test
assignee: []
created_date: '2026-11-28'
labels:
  - project:nvim-config
  - genja-ask.nvim
dependencies: []
ordinal: 223000
---

## Description

genja-ask: `setup(opts)` merged with `vim.tbl_extend`, so a second `setup({ ollama = { models = ...
} })` replaced the whole `ollama` table and lost `end_point` and `api_key`. The defaults table is
empty, so it only showed on a repeated setup (a reload, a later call). Now `vim.tbl_deep_extend`;
`ollama.models` is set from the new opts afterwards, since nvim before 0.12 merges lists by index.
Branch `PR-ask-deep-merge`, commit genja-ask.nvim 47bd8c6. Found while writing the READMEs, TASK-45.

## Acceptance Criteria

- [x] #1 `lua/genja-ask/init.lua` `M.setup()`: deep merge, a new `ollama.models` list replaces the
  old one
- [x] #2 headless check: setup with models {a,b,c} and end_point E, then models {q}: models {q},
  end_point E kept, `send` set

## Verify

- [ ] test: `:lua require('genja-ask').setup({ ollama = { models = { 'x' } } })`, then `<M-?>`,
  target ollama: `<M-m>` lists only x and the configured end point still answers
