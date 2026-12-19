---
id: TASK-224
title: 'finder scoped grep and limits'
status: Needs Test
assignee: []
created_date: '2026-11-28'
labels:
  - project:nvim-config
  - genja-finder
dependencies: []
ordinal: 224000
---

## Description

Take what fits genja-finder from an MCP spec for fd/rg tools: grep in exactly the files live find
lists, the reverse (find the files a grep matched), limits for live grep in big trees, honest
counts when a list is cut, a matches-per-file view, and more fd filters for live find.

Change: `openspec/changes/finder-scoped-grep/`.

## Acceptance Criteria

- [x] #1 scoped grep: a key in live find greps only the marked entries, else all listed ones (after `<M-f>`/`<M-x>`); roots, skip state and `<M-g>` don't widen it; title `in:N files`, `in:10000+` when cut; batched under the Windows command line limit, no file dropped
- [x] #2 matched files: a key in live grep lists the files that matched (same pattern and scope) in live find
- [x] #3 limits: `--max-filesize` (default 10M), matches per file (default 200, off = nil), total line cap (default 20000) that stops the job, shown in the status; ack/grep apply what they support
- [x] #4 counts: es/locate and the line cap ask for one more than the cap; `15000+` vs `15000`; grep status `N hits in M files`
- [x] #5 matches per file: rg `--count-matches` rows sorted by count, `<CR>` greps in that file; other backends notify
- [x] #6 fd filters: changed within, type, sort, cycled like `<M-g>`; skipped with a title note for other backends
- [x] #7 grep entries with drive colon paths and an explicit absolute cwd work
- [x] #8 README.md, `doc/genja-finder.txt`, plugin CLAUDE.md, config cheatsheet updated

## Verify

- [x] test: headless unit checks (batching, count parsing, +1 cap, filter flags)
- [ ] manual: the steps in doc-80 (guide-finder-scoped-grep), one section per feature

## Decisions 2026-11-28

- origin: MCP find_and_grep spec, user approved the analysis; built in a background agent without questions
- `<M-s>` both ways: live find -> grep in the listed files; live grep -> find the matched files. `<F1>` unchanged
- `<M-m>` matches per file (toggle); `<CR>` or the marked rows -> scoped grep
- `<M-a>` changed within (any > 1d > 1w > 30d), `<M-d>` type (file > dir > any, file is today's default), `<M-o>` sort (backend > path > newest > largest)
- options: `max_files` 10000, `batch_budget` 24000 (shared); grep `max_filesize` '10M', `max_count` 200, `max_lines` 20000 (`false` turns one off: `nil` in opts can't override a default); find `changed` 'any', `kind` 'file', `sort_by` 'none' (not `type`/`sort`: the opts also go to telescope)
- batches run one after another in one finder; a file longer than the budget gets its own batch
- in a scoped picker `<M-r>`, `<M-Up>`, `<M-i>` leave the list alone and notify
- sort is done in Lua after the list is read, so it also works with rg `--files`; es/locate skip it
- count mode drops `-m`, so counts are exact
- `<M-s>` leaves directories out (live find with type dir/any), else rg would search below them
- the `+1` cap counts raw backend lines; es/locate entries dropped by the path filter afterwards still count

## Build 2026-11-28

Guide: doc-80 (`backlog/docs/doc-80 - guide-finder-scoped-grep.md`).

- plugin genja-finder.nvim, branch `PR-finder-scoped-grep` (worktree `~/ws/wt/genja-finder-scoped-grep`):
  cc97e9b scoped grep, df49a90 limits, 3920967 counts, c7ac52b matches per file, 6235861 fd filters
- config, branch `PR-finder-scoped-grep` from v2026 (worktree `~/ws/wt/nvim-finder-scoped-grep`): 67c4222 cheatsheet
- checks: headless unit checks (10,000 paths batched: 38 commands, longest 23953 chars, each file once; count parsing; +1 cap; filter flags per backend; sort order) and a headless picker smoke run (find -> `<M-s>` -> grep -> `<M-m>` -> `<M-s>`) passed
- not run: config `tests/telescope-keymaps` (loads the live plug-wip), ack/GNU grep/locate backends, anything by hand

## Notes

- 2026-12-19 (TASK-401 run): the Verify manual box stays open. The scoped-grep code is on the
  unmerged plugin branch `PR-finder-scoped-grep` (worktree `~/ws/wt/genja-finder-scoped-grep`),
  not in the plugin checkout the config tests load; the doc-80 steps are a manual session.
  `tests/telescope-keymaps/test_finder.lua` covers the prompt filter flags (`<M-g>`), which are
  on the main checkout.
