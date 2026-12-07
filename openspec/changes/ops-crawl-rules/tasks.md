# Tasks

## 1. Build

- [x] 1.1 the rules by name, place and layout in `lib/local/crawl_rules.dart`
- [x] 1.2 the walk: a repository from the listing, a stat only at the depth limit, the rules in
  place of `skip` and `skipTrees`
- [x] 1.3 default depth 7; PLAN.md's CRAWL setting says so
- [x] 1.4 tests: one stat at the limit; a checkout inside `build`; caches by name, place and
  layout; system folders on another drive

- [x] 1.5 the folder limit as a setting (Crawl limit, 1,000 to 1,000,000, default 20,000), with
  tests for the state, the stop message and the Settings tab

- [x] 1.6 rules from the games and tools folders: catalogue, installed program, install prefix,
  `pub-cache` names, and the dead-end group in the walk; tests for each, with a case that must not
  be skipped
- [x] 1.7 measured on the real disk against the old crawl: the same repositories found on `C:/` and
  the home folder, at depth 5 and 7

- [x] 1.8 skip rules for WordPress core, `.claude` and `.grok` (not their worktrees), and game
  saves under Documents
- [x] 1.9 `ops.exe --crawl` with `--depth`, `--limit`, `--skips`; the runner binds the console;
  `make crawl`; unit tests for the arguments and the report

## 2. Verify

Hands-on checks, kept apart from the build steps.

- [ ] 2.1 Repos on the home folder: the console's scan report shows fewer folders visited and a
  shorter time than on `main` with the same depth
- [ ] 2.2 a checkout inside a folder named `build` is listed; nothing inside `bin` or `vendor` is
- [ ] 2.3 with depth 7, the crawl does not stop at the 20,000-folder limit on the home folder
- [ ] 2.5 `make crawl dir=C:/Users/me` in PowerShell prints the report in the terminal after the
  command, with no window, and `$LASTEXITCODE` is 0; the same with `> out.txt` writes the file;
  `ops.exe --crawl --depth 0` prints the problem and the usage (exit code 2)
- [ ] 2.4 Settings > Opening > Crawl limit: type 50000, crawl again; a number below 1,000 is flagged
  and not saved; the value is still there after a restart
