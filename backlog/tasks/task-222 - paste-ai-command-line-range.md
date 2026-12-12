---
id: TASK-222
title: 'paste-ai: line range on the command'
status: Needs Test
assignee: []
created_date: '2026-11-28'
labels:
  - project:nvim-config
  - genja-paste-ai.nvim
dependencies: []
ordinal: 222000
---

## Description

paste-ai: with a range, `:PasteSearch`, `:Wot` and the fixed-provider commands always searched the
last visual selection (`'<`, `'>`), so `:3,5Wot` searched whatever was selected last. Now the
range's lines (`line1` to `line2`) are the query; when the range is the last selection's lines
(`:'<,'>`) the selection is used as before, so a charwise selection stays charwise.
Branch `PR-paste-ai-fixes`, commit genja-paste-ai.nvim 9d11115. Found while writing the READMEs,
TASK-45.

## Acceptance Criteria

- [x] #1 `lua/genja-paste-ai/init.lua`: `range_text(cmd)` replaces `last_selection()` in
  `M.command()`, for both the flag and the fixed-provider path
- [x] #2 headless check: `:3,5Wot` searches lines 3 to 5, `:2,3Google` lines 2 and 3, a charwise
  `:'<,'>PasteSearch` only the selected text, no range the current line

## Verify

- [ ] test: select a word, `<Esc>`, then `:3,5Wot` elsewhere: the browser query is lines 3 to 5,
  not the word
