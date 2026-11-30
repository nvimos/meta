# Tasks

## 1. Build

- [x] 1.1 scoped grep: `<M-s>` in live find greps exactly the listed or marked files, batched under `batch_budget`, `max_files` cap, `in:N files` title; `<M-s>` in live grep lists the matched files in live find
- [x] 1.2 limits: `max_filesize`, `max_count`, `max_lines` for live grep, per backend as supported
- [x] 1.3 counts: one past the cap for es, locate and the grep line cap; `N hits in M files`, `N+` when capped
- [x] 1.4 matches per file: `<M-m>` rg `--count-matches`, sorted by count, `<CR>` greps in that file
- [x] 1.5 fd filters: `<M-a>` changed within, `<M-d>` type, `<M-o>` sort; `(fd only)` in the title elsewhere
- [x] 1.6 drive colon paths in grep entries checked
- [x] 1.7 README.md, `doc/genja-finder.txt`, plugin CLAUDE.md, config `readme.cheatsheet.md`

## 2. Verify

- [x] 2.1 headless unit checks: batching (10,000 long paths), count parsing, +1 cap, filter flags per backend
- [ ] 2.2 by hand: the steps in the guide (doc-80)
