---
id: TASK-212
title: 'treesitter parsers per enabled language'
status: Needs Test
assignee: []
created_date: '2026-11-27'
labels:
  - project:nvim-config
  - completion
dependencies: []
ordinal: 212000
---

## Description

The treesitter parsers come from a fixed list in the config's `lua/lazyp/my/load-treesitter.lua`,
apart from the languages switched on in genja-completion011. Each language module (and each
completion feature that needs one) names its parsers next to its servers and tools; the config
installs the parsers of the enabled languages plus a short base list, instead of the fixed list.
Nothing is uninstalled; leftovers show in `:checkhealth genja.lsp` and `make status`.

Change: `openspec/changes/lang-treesitter-parsers/`.

Guide: `backlog/docs/doc-77 - guide-treesitter-parsers.md`.

## Acceptance Criteria

- [x] #1 `parsers` field in `genja.Lang`, filled in every language module (mapping in the proposal, checked against LazyVim and AstroCommunity)
- [x] #2 features gitcommit, gitignore and sshconfig name their parsers
- [x] #3 `require('genja.lsp').parsers()`: base list plus enabled languages and features, without loading mason
- [x] #4 `load-treesitter.lua` installs `parsers()` plus the config's own short list (yaml, xml), still scheduled after the first screen
- [x] #5 `:checkhealth genja.lsp` lists parsers wanted but missing, and installed but not wanted
- [x] #6 `make status` in `tests/` shows the parsers per language
- [x] #7 plugin README, plugin CLAUDE.md and the config's CLAUDE.md ("Filetypes and parsers") updated
- [x] #8 `:PruneParsers` shows the leftovers and asks before uninstalling

## Build 2026-11-28

Built by a background agent; not merged.

- plugin genja-completion011, branch `PR-lang-treesitter-parsers` (worktree
  `C:/Users/jazzo/ws/wt/genja-completion011-lang-treesitter-parsers`): cd86095
- config, branch `PR-lang-treesitter-parsers`: b9e2f41
- the config's own list (yaml, xml) is the `lsp.parsers` option in
  `lua/lazyp/new/genja-completion011.lua`, not a list inside load-treesitter.lua: the plugin needs it
  too, or checkhealth, `make status` and `:PruneParsers` would count yaml and xml as leftovers
- load-treesitter.lua waits for genja-completion011's `LazyLoad` before it installs: before setup,
  `get()` doesn't know the spec's `enabled` table, and requiring the plugin earlier would load it
- go gets `gowork` (LazyVim's go extra); vue and astro get `css`, angular `scss` (LazyVim extras);
  `parsers()` adds a wanted parser's `requires` (cpp needs c) when counting leftovers
- checked headless: every changed Lua file loads; `parsers()` gives the expected list with c_cpp,
  laravel, twig, go, php on; `state()` against the installed parsers lists missing c, cpp, gowork,
  query and leftovers such as angular, astro, blade, twig, vue on this machine
- not run: the treesitter install itself, `:checkhealth` in a UI, `:PruneParsers`, `make status`,
  the test suite

## Verify

- [ ] manual: switch `c_cpp` on in `local.lua`, restart; `c` and `cpp` get installed and a `.c` file highlights
- [ ] manual: switch a language off; its parsers are no longer installed on a fresh data dir, and checkhealth lists the old ones as not wanted
- [ ] manual: `make startup` shows no new cost before UIEnter

## Ranking

- ask: 2 (answered 2026-11-27)
- tokens: ~32k

## Decisions 2026-11-27

- Laravel parsers (`blade`, `vue`) in a new `lang/laravel.lua`, Twig (`twig`) in a new `lang/twig.lua`; both off by default
- php keeps `php`, `php_only`, `phpdoc`, `html`
- leftovers (installed but not wanted) listed in `:checkhealth genja.lsp` and `make status`
- `:PruneParsers` shows the leftovers and asks before uninstalling them; never runs by itself
- the name `:PruneParsers` (verb then noun, like `:EnableLang`) goes on the review-the-defaults list
- built in a background agent: PR branches `PR-lang-treesitter-parsers` in genja-completion011 and in the config

## Notes

- 2026-12-19 run `20261219T122304Z` (TASK-398): Verify boxes left open:
  - switch `c_cpp` on in local.lua, restart, c/cpp installed and .c highlights: manual parser install and visual highlight check; feature is on unmerged `PR-lang-treesitter-parsers` (config `b9e2f41`, plugin `cd86095`), not in v2026
  - switch a language off; parsers no longer installed on a fresh data dir, checkhealth lists old ones: manual fresh-data-dir install check; same unmerged branch
  - `make startup` shows no new cost before UIEnter: manual timing check on that unmerged branch; not run here
