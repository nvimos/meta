# Tasks

## 1. Build

- [ ] 1.1 the fixture: a zip of `nvimos-meta`'s planning files and its branch list, checked in
  under the frontend's `test/fixtures/`; a `make` target refreshes it from a project; tests unpack
  it into a temp repo through `keepForCleanup`
- [ ] 1.2 a harness that opens the Tasks mode on the fixture in a widget test, with `APPDATA` in a
  temp folder, and drives one interaction in one view
- [ ] 1.3 structural budgets per view and interaction: widgets rebuilt, elements mounted, calls of
  `inbox()` and the parsers, `rows()` and the sidebar counts `identical` after a cursor move
- [ ] 1.4 timings per view and interaction (cursor move, row click, opening the detail, switching
  to the view), a printed table, generous thresholds
- [ ] 1.5 views: Inbox, Open tasks, To Do, In Progress, Needs Test, Done, Dropped, All tasks,
  Changes, Milestones (not Legacy notes)
- [ ] 1.6 `UiTiming` spans `tasks.move` and `tasks.select` with `markPainted()`
- [ ] 1.7 `make snappy`: a profile-mode `integration_test` on the Windows app with frame timings
  for the same interactions
- [x] 1.8 a selection-only notice rebuilds only the list rows and the detail panel; the
  structural budget for a cursor move is tightened to match

## 2. Verify

- [ ] 2.1 the structural checks fail with the per-read getters put back (`Task.labels`,
  `Change.taskId`) and pass without them
- [ ] 2.2 `make test` stays green on two runs in a row (no flaky threshold)
- [ ] 2.3 the `nvimos_*` count in `%TEMP%` is the same before and after a run
- [ ] 2.4 `make snappy` prints the frame timings per view; thresholds set from its numbers
- [ ] 2.5 in the app: `j` / `k` through Open tasks and a click on a task feel immediate;
  `make timings` shows `tasks.move` under one frame in a release build
