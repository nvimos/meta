---
id: doc-78
title: 'Guide: genja-completion011 startup (LSP on the first file, mason on idle)'
type: guide
created_date: '2026-11-28'
---

# Guide: genja-completion011 startup

TASK-213. Branch `PR-comps-startup-cost` in genja-completion011 (ceb2755) and in the config
(3bf9f53), both stacked on `PR-lang-treesitter-parsers`: merge that one first.

## What it does

genja-completion011 still loads at VeryLazy (or on the first file), but its `setup()` now sets up
completion only. The LSP part starts on the first file whose filetype has a server: the servers'
configs, then the installed servers from a cache in `stdpath('state')/genja-lsp/installed-servers.json`,
with mason's bin put on PATH. Mason itself is not loaded then.

About 3 seconds later mason loads in the background: it rewrites the cache, installs servers that
are missing, installs missing Mason tools (the languages' tools and the config's linters from
`lua/genja/ext/lint.lua` `M.mason`), and hooks up "attach after install". Installs are silent; only
a failed one notifies.

The first start after the change has no cache: mason loads at once, as before, and writes it.

`:Mason`, `:MasonInstall` and the other mason commands work before mason has loaded: they load it
first.

## How to use it

Nothing to do. To check what was cached: `:e ~/AppData/Local/nvim-data/genja-lsp/installed-servers.json`.

## How to test it

1. Merge or check out both branches (after `PR-lang-treesitter-parsers`)
2. Start `nvim foo.lua` once (no cache yet: mason at once), quit; the cache file now exists
3. `nvim` with no file: `:lua =package.loaded.mason` gives `nil`; `:` completion works
4. `nvim foo.lua`: lua_ls attaches to the first buffer without `:e` (`:checkhealth vim.lsp` or the
   statusline); `:lua =package.loaded.mason` is `nil` in the first second, a table after ~3 s
5. `nvim foo.php`: phpactor attaches to the first buffer
6. `:Mason` right after start, before the 3 s: the mason window opens
7. Delete one installed server folder under `nvim-data/mason/packages/` (e.g. a small one you can
   reinstall), start nvim with a file of that language: it installs in the background and attaches
   when done; no message unless the install fails
8. stylelint (in lint.lua `M.mason`, not installed here): start nvim with any file, wait: it gets
   installed silently; the comps011 test "mason: linters installed" stops failing on it
9. Measure: `make startup-jitprof-plugins N=5` on the main trunk and on the branch; the branch
   shows no mason lines for an empty start. Note the numbers in TASK-213
10. Tests: `cd tests; make test D=comps011 G=lsp`, `G=ready`, `G=mason`, `G=cmp`
