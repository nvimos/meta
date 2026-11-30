---
id: doc-79
title: 'Untested, 2026-11-28'
type: guide
created_date: '2026-11-28'
---

# Untested, 2026-11-28

One feature per line, in the order to try them. Mechanical checks were run by Claude (below);
the lines left open are for trying the features by hand, to learn them.

## Checked by Claude (2026-11-28, headless)

- [x] passed: every changed Lua file in both plugin branches and both config branches loads (`loadfile`)
- [x] passed: `require('genja.lsp').parsers()` with c_cpp, laravel, twig, go, php on gives the expected list; `require('genja.lsp.parsers').state()` lists missing and leftover parsers against this machine's install
- [x] passed: `--clean` harness with PR-comps-startup-cost: setup loads no mason; no cache: mason at once and the cache is written; with the cache: the first `.lua` buffer enables lua_ls without mason, lua_ls attaches, mason loads after ~3 s, `:MasonInstall` exists then
- [ ] not run: `make test D=comps011 G=lsp`, `G=ready`, `G=mason`, `G=cmp` (they load the live plug-wip, not the branches); run them after merging
- [ ] not run: `make status`, `make startup`, `make startup-jitprof-plugins N=5` on both branches

## To try by hand

- [ ] treesitter parsers per language: `:checkhealth genja.lsp` parsers section, then switch `c_cpp` on and restart (genja-completion011 lua/genja/lsp/parsers.lua, config lua/lazyp/my/load-treesitter.lua) -> backlog/docs/doc-77 - guide-treesitter-parsers.md
- [ ] parsers in make status: `cd tests; make status`, the treesitter parsers table and the leftovers line (tests/helpers/status.lua) -> backlog/docs/doc-77 - guide-treesitter-parsers.md
- [ ] :PruneParsers: run it, answer No, then Yes; checkhealth shows no leftovers (genja-completion011 lua/genja/lsp/parsers.lua) -> backlog/docs/doc-77 - guide-treesitter-parsers.md
- [ ] laravel and twig languages: switch `laravel` on, restart, open a `.blade.php` view (genja-completion011 lua/genja/lang/laravel.lua, twig.lua) -> backlog/docs/doc-77 - guide-treesitter-parsers.md
- [ ] empty start without LSP: `nvim` with no file, `:lua =package.loaded.mason` is nil, `:` completion works (genja-completion011 lua/genja/lsp/init.lua) -> backlog/docs/doc-78 - guide-comps-startup.md
- [ ] first file attaches: `nvim foo.lua`, then `nvim foo.php`; the server attaches without `:e`, mason loads ~3 s later (genja-completion011 lua/genja/lsp/init.lua, lsp/cache.lua) -> backlog/docs/doc-78 - guide-comps-startup.md
- [ ] mason commands before mason: `:Mason` right after start (genja-completion011 lua/genja/lsp/init.lua) -> backlog/docs/doc-78 - guide-comps-startup.md
- [ ] missing server installs on idle: remove one server folder under mason/packages, start with a file of it (genja-completion011 lua/genja/lsp/init.lua) -> backlog/docs/doc-78 - guide-comps-startup.md
- [ ] missing Mason tools (linters) install on idle: stylelint gets installed silently after a start with a file (config lua/lazyp/new/genja-completion011.lua `tools`, lua/genja/ext/lint.lua) -> backlog/docs/doc-78 - guide-comps-startup.md
- [ ] startup numbers: `make startup-jitprof-plugins N=5` on the main trunk and on PR-comps-startup-cost, note them in TASK-213 (Makefile.startup.mk) -> backlog/docs/doc-78 - guide-comps-startup.md
- [ ] zen layouts: the test session in PR-zen-z3's `todo-test/zen-modes.md`, z1/z2/z3/z0 (lua/genja/map-plugin/zenmode.lua) -> TASK-21, backlog/docs/doc-37 - guide-zen-toggles.md
- [ ] Kubernetes YAML lookup: the test session in PR-k8s-yaml's `todo-test/k8s-yaml.md`, `gK` and `:K8sHelpBuild` in a manifest (config branch PR-k8s-yaml, plugin PR-yaml-lang) -> TASK-26
- [ ] plugin READMEs: read the READMEs of genja-ask, genja-claudefterm and genja-paste-ai, and the cheatsheet sections for them (readme.cheatsheet.md, 4cc8ed8) -> TASK-45
