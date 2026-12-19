---
id: TASK-398
title: 'nvim tests: LSP, treesitter and languages'
status: Needs Test
assignee: []
created_date: '2026-12-19'
labels:
  - project:nvim-config
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 398000
---

## Description

Change: `release26-final-spring` (openspec/changes/release26-final-spring).
Source tasks (their Needs Test / Verify boxes): TASK-102, TASK-212, TASK-22, TASK-23, TASK-95.

Tests are mini.test files under `tests/<area>/test_*.lua` in the nvim config (`C:/Users/jazzo/AppData/Local/nvim`), run headless with `make D=<area>` in `tests/` (see `tests/Makefile`, `tests/minimal_init.lua`). Drive the real behaviour: load the config, feed keys with `vim.api.nvim_feedkeys` / `nvim_input`, call the command, then assert on buffers, options, keymaps, highlight groups or diagnostics. No window and no human. Work in a lane worktree `../nvim.ws/<lane>` on `PR-<lane>`. Area: servers start and attach per filetype (lua_ls, phpactor, gopls, ts), treesitter parsers installed only for enabled languages, mason does not install during tests (`g:genja_lsp_no_install`). Reuse `tests/comps011`.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 every automatable box of the source tasks is proved by a headless test, listed in the task's notes with the box it proves
- [x] #2 the new tests pass in `tests/` (`make D=<area>`) and are not flagged slow unless they must be; no fixture or process is left behind
- [x] #3 boxes that need eyes, hardware or another machine stay open, each with one line saying why; source task notes updated, status unchanged (only the user sets Done)
<!-- AC:END -->

## Notes

- 2026-12-19 run `20261219T122304Z`, lane `tests-languages`, branch
  `PR-tests-languages`, worktree `../nvim.ws/tests-languages` from `v2026`
  `8121496`; commit `ebce879`. No config/plugin edits; new tests only under
  `tests/languages/`.
- Tests: `make D=languages` in `tests/` -> 10 cases, `Fails (0) and Notes (0)`
  (all new cases included in the default run; powershell grn is the slowest
  at ~4.5 s with `slow = 15000`, like the existing `lsp: powershell_es`).
  `make D=comps011 G=receipts` -> 1 case `mason: receipts`, Fails (0).
  Temp files removed in `post_case`; clients stopped and child stopped after
  each case; main `lua/genja/lsp/local.lua` compared unchanged after the
  `-save` case.
- TASK-102 Verify boxes proved:
  - grn, type a name, `<CR>` -> `tests/languages/test_rename_inline.lua`
    `grn: type a name and <CR> calls LSP rename` (renames through the real
    map-lsp key and inline float; LSP rename call recorded); real server
    rename applied in `test_lsp_settings.lua` `powershell_es: grn renames a
    .ps1 variable without a disclaimer`.
  - menu open, `<C-j>` inserts item and float stays, `<CR>` renames ->
    `test_rename_inline.lua` `menu open: <C-j> accepts the item and keeps the
    float; <CR> renames`.
  - `<Esc><Esc>` leaves name unchanged -> `test_rename_inline.lua`
    `<Esc><Esc>: cancels without a rename`.
  - powershell_es setting -> `test_lsp_settings.lua` `powershell_es: rename
    disclaimer setting is applied` checks the actual PSES key
    `settings.powershell.rename.acceptDisclaimer = true` (and
    `createParameterAlias = false`); box's guessed
    `renameSymbol.acceptRenameDisclaimer` is wrong, verified by the real
    rename below.
  - restart nvim, grn on .ps1 variable, no disclaimer, rename applied ->
    `test_lsp_settings.lua` `powershell_es: grn renames a .ps1 variable
    without a disclaimer` (real headless PSES).
  - `:EnableLang python` in .py attaches, `-off` stops ->
    `test_enable_lang.lua` `EnableLang python: a .py buffer attaches, -off
    stops it` (pyrefly + ruff are the current Python servers; pyright wording
    in the box is outdated).
  - `:EnableLang -save typescript` writes local.lua, comments kept ->
    `test_enable_lang.lua` `EnableLang -save: writes local.lua and keeps
    comments` (temp rtp local.lua; on/off, both comments kept).
  - `<F2>` off-language buffer lists item -> `test_enable_lang.lua` `<F2>: an
    off-language buffer lists EnableLang <lang>` (svelte).
  - `make -n -f Makefile.lazy.mk sync` lists two nvim lines ->
    `tests/languages/test_makefile.lua` `make -n -f mk/Makefile.lazy.mk sync
    lists two nvim lines` (file is in `mk/` on v2026; output has
    update-treesitter and Lazy! sync).
  - `make D=comps011 G=receipts` -> command run in the lane worktree, 1 case,
    Fails (0).
  - `<leader>dv` opens right of code, not below ->
    `test_lsp_settings.lua` `<leader>dv: dap-view opens right of the code`
    (real dap-view window row equals code row, col at/after code width).
- TASK-102 Verify boxes left open:
  - `make mason-luals`, then `make mason`: reinstalls Mason tools (machine change)
  - `make mason-luals` with nvim open on a lua file: kills/reinstalls lua-language-server with a live nvim
- TASK-212 Verify left open (all three): manual parser install/UI checks, and
  the feature is on unmerged branches (`PR-lang-treesitter-parsers` config
  `b9e2f41`, plugin `cd86095`), not in v2026.
- TASK-22 Verify left open: `try it by hand` needs a real PHP/Drupal/Symfony/
  Behat project and user hands-on check.
- TASK-23 Verify left open: `try it by hand` needs a real Go project and user
  hands-on check.
- TASK-95 Verify left open: sample app per framework (Vue/Angular/Svelte/Astro/
  React) and Node/Chrome breakpoint debugging need real apps and debugger UI.
- Review: `subq-savant-1.4-free` timed out, `iceman-contributor-free` protocol
  error, `beam-contributor` verdict ok (notes only: powershell case skips if
  powershell is disabled in local.lua, temp cleanup checked, commit marks ok).
- Finding outside the boxes: `<F2>` on a `.ts` buffer offers `EnableLang
  angular` instead of typescript because `disabled_lang_for` returns the first
  disabled language whose server filetypes match (angularls lists typescript);
  noted for the plugin lane, not changed here.
