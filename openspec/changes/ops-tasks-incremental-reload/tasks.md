# Tasks

Built on `PR-tasks-incremental-reload` (2026-11-28, 5 commits), merged into ops `main` 2026-11-30
(`67a75d9`).

## 1. Measure

- [x] 1.1 `tasks.go` span with `markPainted()` (facet switch) and `tasks.query` (a filter keystroke)
- [x] 1.2 the load split into spans: `tasks.load/read`, `tasks.load/git` (the parse is `tasks.rebuild`)

## 2. Planning watcher

- [x] 2.1 `RepoBackend.planningChanges` (`PlanningChange`: paths relative to the planning root, or `all`)
- [x] 2.2 `PlanningWatcher` in `lib/local/` on the planning folders under the tracking root; the repo
  watcher's paths when the planning is the repo itself; restart and `all` on an error or a
  `.nvimos` change
- [x] 2.3 `NvimBackend.planningChanges` from the relay's `files` / `write` paths (not tried against a
  real relay)

## 3. Incremental load

- [x] 3.1 `Workspace.loadPaths`: read, patch, re-parse only the changed files; drop removed ones
- [x] 3.2 `_onGit`: an index or refs change refreshes branches and ahead counts, reads no planning file
- [x] 3.3 the stat check on an index or refs change and every 5 minutes
- [x] 3.4 full load on opening, a tracking change, a watcher `all`, and refresh by hand

## 4. Refresh by hand

- [x] 4.1 key `r` (handler, `keyTable`, PLAN.md Keys) and a button by the project name

## 5. Search and checks

- [x] 5.1 `searchText` as `late final`; the query lowercased once
- [x] 5.2 snappy check: a query typed, five facet switches, no file read or parsed
- [x] 5.3 tests: `planning_watcher_test`, `workspace_reload_test`, `tasks_refresh_test`
- [x] 5.4 PLAN.md and CLAUDE.md
- [ ] 5.5 the Linux watcher (one watch per directory); later
- [ ] 5.6 the facet switch itself: 110-293 ms and 685-1,533 widgets per switch in the debug widget
  test, with no I/O; check in the profile app (`make snappy-app`) and narrow the rebuild if it is
  felt
