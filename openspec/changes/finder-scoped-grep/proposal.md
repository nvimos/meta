# finder: scoped grep, limits and counts

Status: Accepted, built (backlog TASK-224, Needs Test)

## Why

The user pasted a spec for three MCP tools: `list_files` (fd), `search_content` (rg) and
`find_and_grep`, which lists files first and then searches only in those. The question was which
of its limits, features and its combined flow fit genja-finder, leaving the MCP and language parts
out. The analysis was approved as it stands; the details below are the judgment calls made while
building it.

The two live pickers already share a scope (root, skip set, `<F1>` switch), but they don't share
results. Finding the twelve files that matter and then grepping only in them takes a detour today:
a narrower root, a glob typed by hand, or a filter after the fact. The MCP spec's
`find_and_grep` names the missing step: hand the list to the search.

The other half is about big trees. Live grep in `home` or in a repo with vendored code can flood
the picker: one minified file with ten thousand matches, a log file of 300 MB, or 200,000 hits that
telescope keeps sorting. The MCP spec caps file size, matches per file and total output, and it
says when a list was cut. genja-finder caps es and locate at 15000 paths and says nothing when it
does.

Not carried over: the spec's boundary checks, argument validation and single process runner. The
per-backend builders and the `<M-c>` command popup already cover what they are for here.

## Use cases

Mira works on a Symfony app. She opens live find, types `Controller`, narrows with `<M-f>` to
`Admin`, and sees 14 files. She presses `<M-s>`: live grep opens with `in:14 files` in the results
title, and `denyAccess` finds the three controllers that miss a check. Nothing in `vendor/` shows
up, whatever the skip set says.

Later she greps `TODO` in the whole repo and gets `3100 hits in 412 files`. She presses `<M-m>`:
one row per file with its count, the busiest first. `<CR>` on `src/Legacy/Importer.php  (311)`
greps `TODO` in that file only. Back in the full grep, `<M-s>` lists the 412 files in live find, so
she can `<M-f>` them by name and `<M-s>` again into a grep for `FIXME` in just those.

Tomas greps `function` from his home dir. The grep stops at 20000 lines and the status says
`20000+ hits in 1830 files`; a 40 MB SQL dump is skipped by the file size cap, and a bundled
library with 5000 matches shows only its first 200.

In live find with fd, `<M-a>` cycles `changed:1d`, `1w`, `30d`; `<M-d>` lists directories instead
of files; `<M-o>` sorts the list newest first. With es, the title says `changed:1w(fd only)`.

## Technical

### Scoped grep (find -> grep)

- `<M-s>` in live find collects the marked entries, else every entry the picker lists now (the
  sorter's current results, after `<M-f>`/`<M-x>`), as paths relative to the scanned dir
- live grep gets `files` (the list) and `files_cwd`; the commands run there with the files as
  arguments; rg: no excludes, `--no-ignore`, so the list is searched as is; `<M-g>` globs only
  narrow it (rg applies `-g` to explicit paths, checked); grep without `-r`
- Windows' CreateProcess takes at most 32,767 UTF-16 units and rg can't read a path list from a
  file, so the files go in batches: every command (base args + pattern + its files) stays under
  `batch_budget` (24,000) characters, counted as bytes plus quotes and escapes; one finder runs the
  batches one after another and lists their output as one result list; a single file over the
  budget gets a batch of its own, never dropped
- `max_files` (10,000): more listed entries are cut; the title says `in:10000+`
- `<M-r>`, `<M-Up>`, `<M-i>` in a scoped picker leave the list alone and say so; `<F1>` switches as
  before, to an unscoped picker with the pattern

### Matched files (grep -> find)

- `<M-s>` in live grep runs the same search with `--files-with-matches` (rg; grep `-l`, ack `-l`),
  batched when the grep is scoped, asynchronously, and opens live find over that list
  (`matched:N`); from there `<M-s>` scopes a grep again

### Limits (live grep)

- `max_filesize` `'10M'`: rg `--max-filesize`; GNU grep and ack have no such flag
- `max_count` 200: matches per file, `-m` in rg, GNU grep and ack; `nil` turns it off
- `max_lines` 20000: the finder stops reading after that many lines and ends the job

### Counts

- capped backends are asked for one more than the cap: es `-n max+1`, locate `-l max+1`, the
  grep line cap reads one line past `max_lines`; that extra line only sets `capped`
- status: `N hits in M files`, `N+ …` when capped; es/locate `15000+ files` vs `15000 files`

### Matches per file

- `<M-m>` in live grep reopens it with `count`: rg `--count-matches` without `-m`, rows
  `count  path`, a sorter that orders by count, highest first; `<CR>` (or the marked rows) opens a
  scoped grep in those files with the pattern; `<M-m>` again goes back; other backends notify

### fd filters (live find)

- `<M-a>` changed within: any > 1d > 1w > 30d (`--changed-within`)
- `<M-d>` type: file > dir > any (`--type f`, `--type d`, none); file is today's default
- `<M-o>` sort: backend order > path > newest first > largest first; done in Lua after the list
  is read (stat per file for newest/largest), so it works for rg `--files` as well; ties in the
  fuzzy score keep that order
- es, locate, rg: changed and type are skipped and the title says `(fd only)`; es and locate skip
  sort too

### Drive colons

`gen_from_vimgrep` parses `C:/x/file.lua:12:3:` correctly with an explicit absolute cwd (checked
headless); the GNU grep wrapper's `^(.-):(%d+):` too. The count parser takes the last colon.

## Impact

- genja-finder.nvim: new `jobs.lua` (batched multi-command finder, line cap, static sorted
  finder), `grep.lua`, `find.lua`, `scope.lua`; README.md, `doc/genja-finder.txt`, CLAUDE.md
- config: `readme.cheatsheet.md` only, keys listed
- risk: telescope's async finder API is internal (`telescope.async_job`); the new finder copies
  the shape of `async_job_finder`
