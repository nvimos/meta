---
id: TASK-213
title: 'cut genja-completion011 startup cost'
status: Needs Test
assignee: []
created_date: '2026-11-27'
labels:
  - project:nvim-config
  - completion
  - performance
dependencies: []
ordinal: 213000
---

## Description

genja-completion011 is the largest item in a start after the 2026-11-27 profiling session: ~74 ms
own and ~138 ms total warm, ~114 ms own and ~361 ms total cold, loaded at VeryLazy before nvim takes
input. Split it so an empty start sets up only completion and the LSP part (mason, servers) loads
on the first filetype that has a server; touch Mason only when a package is missing; trace the
`spawn` seen during startup. Measure each step with `make startup-jitprof-plugins N=5`.

Change: `openspec/changes/comps-startup-cost/`.

Related: TASK-96 (startup below 1 s).

Guide: `backlog/docs/doc-78 - guide-comps-startup.md`.

## Acceptance Criteria

- [x] #1 an empty start loads blink.cmp and the cmdline sources, no mason or mason-lspconfig
- [x] #2 the first FileType with an enabled server sets up LSP, and that buffer attaches
- [x] #3 installed servers come from a listing of `mason/packages/`; `registry.refresh()`, ensure_installed and tool installs run only when a wanted package is missing, deferred
- [x] #4 `nvim_get_runtime_file()` checks before `require` replaced, the missing-language warning kept
- [ ] #5 the startup `spawn` traced to its caller and moved out of startup or dropped
- [ ] #6 before and after numbers per step noted in this task
- [x] #7 plugin CLAUDE.md updated
- [x] #8 missing Mason tools, the config's linters (lint.lua `M.mason`) included, install on idle, silently; only a failed install notifies

## Build 2026-11-28

Built by a background agent; not merged. Stacked: both branches start from
`PR-lang-treesitter-parsers`, since both change `M.setup()` in `lsp/init.lua` (the `:PruneParsers`
command sits there) and the spec opts in the config's `lua/lazyp/new/genja-completion011.lua`.
Merge `PR-lang-treesitter-parsers` first.

- plugin genja-completion011, branch `PR-comps-startup-cost` (worktree
  `C:/Users/jazzo/ws/wt/genja-completion011-comps-startup-cost`): 7bdf53c
- config, branch `PR-comps-startup-cost`: 95352c3 (`tools` option fed from lint.lua, the
  mason-tool-installer spec calls `require('genja.lsp').load_mason()`)
- #3: the installed list is a cache in `stdpath('state')/genja-lsp/installed-servers.json`
  (lspconfig name + mason package, a receipt stat per server at read), written when mason loads and
  after each install, as decided; not a fresh listing of `mason/packages/` each start
- mason's commands are stubs until mason is set up (they set it up, then run the real command), so
  `:Mason`, `make mason-luals` and the lazy `cmd` trigger keep working
- #5 not done: tracing the `spawn` needs `make startup-jitprof-full`, not run here
- #6: no `make startup-jitprof-plugins` numbers; the user runs `make startup-jitprof-plugins N=5`
  on both branches. One rough headless number from a `--clean` harness (only this plugin, blink,
  lspconfig, mason on the rtp; one run each): the first `.lua` buffer's `:edit` took 121 ms without
  the cache (mason set up at once) and 38-40 ms with it, mason then loading at ~3 s
- checked headless (harness above, `g:genja_lsp_no_install`): setup loads no mason; with the cache
  the first `.lua` file enables lua_ls without mason and lua_ls attaches; mason is loaded after the
  idle delay and `:MasonInstall` exists then; no cache: mason at once, cache written
- not run: the config's test suite (`make test D=comps011 G=lsp/ready/mason/cmp`; it loads the
  live plug-wip, not this branch), an interactive start, an install of a missing server or tool

## Verify

- [ ] test: `make test D=comps011 G=lsp`, `G=ready`, `G=mason`, `G=cmp` pass in `tests/`
- [ ] manual: `nvim` with no file; `make startup-jitprof-plugins N=5` shows no mason lines
- [ ] manual: `nvim foo.lua` and `nvim foo.php`; the server attaches to the first buffer without `:e`
- [ ] manual: remove one installed server folder; on the next start it installs in the background and attaches when done

## Ranking

- ask: 2 (answered 2026-11-27)
- tokens: ~33k (grew ~8k with the server cache)

## Decisions 2026-11-27

- one lazy spec, split inside `comps/init.lua`: VeryLazy sets up completion only; a one-shot FileType autocmd sets up LSP the first time a buffer with an enabled server opens
- the LSP part starts without mason, from a cached list of installed servers in `stdpath('state')`
- mason loads on idle a few seconds later: refreshes the cache, registers the install-success hook, installs what is missing
- missing or broken cache: load mason at once, as today (self-heal, silent)
- built in a background agent: PR branch `PR-comps-startup-cost` in genja-completion011; stacked on `PR-lang-treesitter-parsers` only if both change the same setup code
- 2026-11-28: missing Mason tools (linters too) install on idle

## Notes

- 2026-12-19 run `20261219T165320Z` (TASK-405, lane `tests-startup`, branch
  `PR-tests-startup`, commits `bb18edc`, `2222123`):
  - Verify #1 (`G=lsp`, `G=ready`, `G=mason`, `G=cmp` pass): `lsp`, `ready`
    and `cmp` pass; `mason` fails one case (`mason: linters installed`:
    drupal-check and eslint not executable), fixed on unmerged `PR-task-41`
    `b8d9c8e`. Open.
  - Verify #2 (`startup-jitprof-plugins N=5` shows no mason lines): on
    `v2026` it does show mason: `mason.nvim` 27 ms median. The split is on
    unmerged `PR-comps-startup-cost` / `PR-lang-treesitter-parsers`; the
    Project Director was asked which branch to prove it on. Open.
  - Verify #3 (`nvim foo.lua`, `nvim foo.php`: the server attaches to the
    first buffer): lua half proved by `tests/startup/test_lazy.lua`
    `lsp: the first lua file attaches lua_ls`, and
    `lsp: an empty start sets up no server`; php not run (phpactor runs in
    WSL here). Open.
  - Verify #4 (remove an installed server; it installs in the background):
    not run, it changes this machine's Mason packages. Open.
  - AC #5 (trace the spawn) and #6 (before/after numbers per step): open; the
    task notes say the user runs `make startup-jitprof-plugins N=5` on both
    branches.
