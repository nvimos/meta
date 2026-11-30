---
id: doc-80
title: 'genja-finder: scoped grep, limits, counts, fd filters (TASK-224)'
type: guide
created_date: '2026-11-28'
---

# genja-finder: scoped grep, limits, counts, fd filters (TASK-224)

Docs live in the plugin: `plug-wip/genja-finder.nvim/README.md` (key table, setup) and
`doc/genja-finder.txt`. Keys also in the config's `readme.cheatsheet.md`. Change:
`openspec/changes/finder-scoped-grep/`.

Branches (not merged): plugin `PR-finder-scoped-grep` (worktree `~/ws/wt/genja-finder-scoped-grep`),
config `PR-finder-scoped-grep` (cheatsheet only, `~/ws/wt/nvim-finder-scoped-grep`). To try it,
check out the plugin branch in `plug-wip/genja-finder.nvim` (or merge it) and restart nvim.

## 1. Scoped grep (`<M-s>`)

What: live find hands its list to live grep. Live grep searches exactly those files: the marked
ones (`<Tab>`), else everything the picker lists now, after `<M-f>`/`<M-x>`. Title `in:N files`.
The other way, `<M-s>` in live grep lists the files that matched in live find (`matched:N`).

Test:

1. `<S-F1>` in the config dir, type `lua genja`, `<M-f>`, type `map`: a handful of files
2. `<M-s>`: live grep opens, results title ends with `in:N files` (N = what was listed)
3. Type `keymap`: only hits in those files; status `N hits in M files`
4. `<M-r>` or `<M-i>`: a note says they don't apply; the list stays
5. `<M-g>` (or type `keymap  -g *.md`): the filter narrows the files, never widens
6. `<M-s>` in that grep: live find with `matched:M`; `<M-s>` again scopes a grep to those
7. Back in live find, mark two files with `<Tab>`, `<M-s>`: `in:2 files`
8. `<F1>` from a scoped grep: an ordinary live find, as before
9. Big list: `<S-F1>` in `~` with fd (`<M-C>` until fd), empty prompt, `<M-s>`: `in:10000+ files`;
   grep something: results come in (batches), `<M-c>` says "first of K batches"

## 2. Grep limits

What: rg skips files over 10M, takes at most 200 matches per file, and the grep stops at 20000
lines. Options `grep.max_filesize`, `max_count`, `max_lines`; `false` turns one off.

Test:

1. `<F1>` in `~` (`<M-r>` to home), grep `the`: the status stops at `20000+ hits in … files`
2. `<M-c>`: the command has `--max-filesize 10M --max-count 200`
3. A minified or big generated file shows at most 200 hits

## 3. Counts

What: es and locate ask for one path more than `max_results`; `15000+ files` means more exist,
`15000 files` that was all. Grep says `N hits in M files`.

Test:

1. `<S-F1>` with es (Everything running), root home, type `.c`: `15000+ files`
2. Type something rare: an exact `N files`, no `+`

## 4. Matches per file (`<M-m>`)

What: live grep switches to one row per file with its match count (rg `--count-matches`, no
per-file cap), highest first, title `per-file`. `<CR>` greps in that file.

Test:

1. `<F1>` in the config dir, type `require`, `<M-m>`: rows `   N  path`, biggest N on top
2. `<CR>` on a row: live grep in that file only (`in:1 files`), same pattern
3. Mark three rows with `<Tab>`, `<CR>`: `in:3 files`
4. `<M-m>` again in count mode: back to the normal hits
5. `<M-C>` to grep or ack, `<M-m>`: a note says it needs rg

## 5. fd filters (`<M-a>`, `<M-d>`, `<M-o>`)

What: live find with fd cycles changed within (any > 1d > 1w > 30d), what is listed (files > dirs >
both) and the order (backend > path > newest > largest). Shown in the results title. With es the
title says `(fd only)`; sort also works with rg.

Test:

1. `<S-F1>`, `<M-C>` until fd. `<M-a>`: title `changed:1d`, only files changed today
2. `<M-d>`: `type:dir`, directories listed; `<CR>` on one opens oil
3. `<M-o>` twice: `sort:newest`, empty prompt shows the newest file first; `<M-o>`: largest first
4. `<M-C>` to es: the title shows `changed:1d(fd only)` and the list is unfiltered
5. `<M-s>` with `type:any`: directories are left out of the scoped grep

## 6. Drive colons

Checked headless: grep rows with absolute paths (`C:/x/file.lua:12:3:`) parse with an explicit
absolute cwd. By hand: from an oil buffer on another drive, `<F1>`, grep: `<CR>` jumps to the line.

## Not run

- the config's `tests/telescope-keymaps` (loads the live plug-wip, not the branch)
- ack and GNU grep backends by hand (ack is not installed here)
- locate (Linux only)
