# Tasks

## 1. Build

- [x] 1.1 the fixture: a plain JSON (one-space indent, each file as a list of lines, so a refresh
  diffs line by line) of the `nvimos-meta` files the Tasks mode parses, with their mtimes and its
  branches (commits ahead, dates); no `backlog/docs/`, `legacy/` or other change notes; structure
  verbatim, prose lines cut to 40 characters, the 3 longest tasks and 2 longest proposals whole
  (`"full": true`); in the frontend's `test/fixtures/tasks_snappy.json`; `make snapshot from=<repo>`
  refreshes it; tests unpack it into a temp repo (one `git fast-import`) through `keepForCleanup`
- [x] 1.2 a harness that opens the Tasks mode on the fixture in a widget test, with `Prefs` in a
  temp folder (`Prefs.baseOverride`), and drives the interactions in every view
  (`test/snappy_tasks_test.dart`, `make snappy`)
- [x] 1.3 structural budgets per view and interaction: widgets built per interaction, a move or a
  click rebuilds no sidebar, header or row content, `rows()` and the sidebar counts `identical`,
  no file parsed; the first `j` that opens the detail is its own interaction (the narrower list
  rebuilds every row)
- [x] 1.4 timings per view and interaction (switch, open, cursor move, row click, opening the
  detail), a printed table, generous thresholds
- [x] 1.5 views: Inbox, Open tasks, To Do, In Progress, Needs Test, Done, Dropped, All tasks,
  Changes, Milestones (not Legacy notes)
- [x] 1.6 `UiTiming` spans `tasks.move` and `tasks.select` with `markPainted()`
- [x] 1.7 a profile-mode `integration_test` on the Windows app with frame timings for the same
  interactions: `make snappy-app` (local mode, `watchPerformance` per `<view>/<interaction>`),
  each run recorded in `out/snappy-app/` with a `history.tsv` trend, compared with the checked-in
  baseline (`make snappy-baseline`): p90 build or raster over 16.7 ms fails, 1.5x the baseline is
  drift (`strict=1` fails on it)
- [x] 1.8 a selection-only notice rebuilds only the list rows and the detail panel; the
  structural budget for a cursor move is tightened to match

## 2. Verify

- [x] 2.1 the structural checks fail with the per-read getters put back (`Task.labels`,
  `Change.taskId`) and pass without them
- [x] 2.2 `make test` stays green on two runs in a row (no flaky threshold)
  (2026-12-04, ops `00e4353` on Windows: both runs +1056 ~1, all passed, 16:22 and 15:46)
  (2026-12-14, rechecked at ops `4cbf53a`: 17 covering files twice green (+51 ~1 each); full
  `make test test_concurrency=2` green (+1299 ~1, 23:22); default 4-file runs hit unrelated git
  timeouts, each file passed at `--concurrency=1`)
- [x] 2.3 the `nvimos_*` count in `%TEMP%` is the same before and after a run
- [x] 2.4 the profile-mode run prints the frame timings per view; thresholds set from its numbers
  (2026-11-28: p90 build at most 6 ms, raster at most 14 ms, all under one frame)
- [ ] 2.5 in the app: `j` / `k` through Open tasks and a click on a task feel immediate;
  `make timings` shows `tasks.move` under one frame in a release build
