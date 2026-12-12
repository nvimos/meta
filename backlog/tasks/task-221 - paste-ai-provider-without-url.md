---
id: TASK-221
title: 'paste-ai: provider without url or paste'
status: Needs Test
assignee: []
created_date: '2026-11-28'
labels:
  - project:nvim-config
  - genja-paste-ai.nvim
dependencies: []
ordinal: 221000
---

## Description

paste-ai: a provider from `setup({ providers = ... })` with neither `url` nor `paste` ended in
`vim.ui.open(nil)`; an unknown name passed to `search(q, name)` failed on indexing nil. `search()`
now notifies (`<name>: provider has no url or paste`, or `unknown provider <name>; known: ...`) and
returns.
Branch `PR-paste-ai-fixes`, commit genja-paste-ai.nvim 8360bf6. Found while writing the READMEs,
TASK-45.

## Acceptance Criteria

- [x] #1 `lua/genja-paste-ai/init.lua` `search()`: notify and return for a provider without url
  or paste, and for an unknown provider
- [x] #2 headless check: no error, no `vim.ui.open` call, the notify text as above

## Verify

- [ ] test: add `providers = { bare = {} }` to the spec's opts, `:PasteSearch -provider bare foo`:
  a warning names the provider, no browser opens
