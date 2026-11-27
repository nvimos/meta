---
id: doc-77
title: 'Guide: treesitter parsers per enabled language'
type: guide
created_date: '2026-11-28'
---

# Guide: treesitter parsers per enabled language

TASK-212. Branch `PR-lang-treesitter-parsers` in genja-completion011 (cd86095) and in the config
(b9e2f41).

## What it does

A language switched on brings its treesitter parsers, as it brings its servers and Mason tools.
Each `lua/genja/lang/<name>.lua` in genja-completion011 has a `parsers` list; the completion
features gitcommit, gitignore and sshconfig name theirs. `require('genja.lsp').parsers()` collects
them with a base list (lua, vim, vimdoc, markdown, markdown_inline, regex, query) and the config's
own (yaml, xml: the `lsp.parsers` option in `lua/lazyp/new/genja-completion011.lua`). The config's
`lua/lazyp/my/load-treesitter.lua` installs that list after the first screen, instead of its old
fixed list of about forty.

Nothing is uninstalled by itself. Parsers left over from a language switched off show in
`:checkhealth genja.lsp` and `make status`; `:PruneParsers` lists them and asks before removing.

Two new languages without a server, off by default: `laravel` (blade, vue) and `twig` (twig).
php keeps php, php_only, phpdoc, html.

## How to use it

- Switch a language on in `lua/genja/lsp/local.lua` (or `:EnableLang -save <name>`) and restart:
  its parsers are built after the first screen, when a C compiler is found
- Laravel views: switch `laravel` on; Symfony or Drupal templates: `twig`
- `:checkhealth genja.lsp`, section "treesitter parsers": missing and leftover parsers
- `:PruneParsers`: removes the leftovers after a yes

## How to test it

1. Merge or check out `PR-lang-treesitter-parsers` in the plugin and the config
2. Start nvim, open a `.lua` file; `:checkhealth genja.lsp`: the parsers section lists what is
   wanted but missing (on this machine: c, cpp, gowork, query until installed) and the leftovers
   (angular, astro, blade, twig, vue and others from the old fixed list)
3. `cd tests; make status`: the "treesitter parsers" table, one row per language with parsers, and
   the line `installed, not wanted (:PruneParsers): ...`
4. Switch `c_cpp` on in `local.lua`, restart, wait a few seconds: `c` and `cpp` get built; open a
   `.c` file, `:InspectTree` shows the tree
5. Switch `laravel` on, restart: blade and vue are no longer leftovers in checkhealth
6. `:PruneParsers`, answer No: nothing changes. Again, answer Yes: the leftovers are gone from
   checkhealth (and from `stdpath('data')/site/parser`)
7. `make startup`: no new cost before UIEnter (the install waits for genja-completion011's load)
