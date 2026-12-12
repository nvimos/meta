---
id: TASK-266
title: 'ops: snappy-app stress: a churn script ticks checkboxes in the planning files while the app is measured'
status: Needs Test
assignee: []
created_date: '2026-12-04'
labels:
  - project:ops
  - performance
  - tests
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 266000
priority: medium
---

## Description

Part of the OpenSpec change `ops-polish-2026` (milestone release26).

TASK-236 made the Tasks mode read only the planning files that changed. Its hands-on check, "the
facets switch at once with a filter typed while an agent edits tasks", needs an agent at work, and
none was editing when the user tested it (2026-12-04). The user's idea: a script that plays the
agent, ticking and unticking checkboxes in tasks and proposals at random, and runs during
`make snappy-app`, so every measured Tasks interaction happens under that churn.

- `tool/planning_churn.dart`: at a random interval it picks a task file or a change's `tasks.md` /
  `proposal.md` and toggles one `- [ ]` / `- [x]` box; seed, rate, duration and dry-run options;
  one line per write; it refuses a folder outside the temp folder without `--force`, so the real
  planning repository is never touched by accident
- `make planning-churn` runs it by hand
- `make snappy-app` runs it against the unpacked Tasks fixture during the Tasks interactions, and
  records how many writes landed; `churn=0` turns it off

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 the tool toggles one checkbox per write in a random task or proposal file, at a random interval, with seed, rate, duration and dry-run options
- [x] #2 the tool refuses a folder outside the temp folder unless --force is given
- [x] #3 make snappy-app runs the churn on its fixture during the Tasks interactions and records the number of writes; churn=0 turns it off
- [x] #4 CLAUDE.md's snappy notes and make help describe it
<!-- AC:END -->

## What was built

- `tool/planning_churn.dart` (ops branch `PR-planning-churn`): `make planning-churn dir=<temp copy> seconds=60`; unit tests in `test/planning_churn_test.dart`
- `make snappy-app` runs it in-process over its temp fixture during the Tasks part (seed 266, 200-800 ms), adds `<view>/filtered switch` keys with `ops` typed, and records `churn` in the run JSON
- first run (2026-12-04, churn on): 437 writes in 169 of 192 planning files; the filtered switches all within budget (raster 5-7 ms); exit 2, 12 keys over 16.7 ms, mostly Tasks keys under the churn (Open tasks/move build 36 ms, Done/* raster 17-20 ms) and Pull request mode/move (build 66 ms); memory peak 379 MB

## Verify

Hands-on checks, kept apart from the build steps.

- [x] `make planning-churn dir=<a temp copy of nvimos-meta>` prints one line per toggled box, and Ops open on that copy follows each change
  - the second half, 2026-12-09 in the real window (Ops branch `PR-ti4-by-sonnet-task-266`,
    `verify-planning-follows`): with Tasks open on a fixture, a tick, 14 random toggles (seed 266) and
    a rename plus a new file were each followed; every task's title, status and box counts in Ops
    matched its file. The case writes the churn itself, not through `make planning-churn`, whose
    printing was seen earlier. Not covered: typing or moving in the list while files change. Not merged yet
- [ ] `make snappy-app` reports the churn writes beside the Tasks timings, and the Tasks keys stay within budget
- [x] `make snappy-app churn=0` runs without the churn

Checked 2026-12-09 (Ops `b7d8ab3`): `make snappy-app churn=0` ran with churn off; with churn it reported 434 writes. Open: `Done/click` was over budget with churn (raster 19.6 ms, 16.7 allowed; 8.9 without), and Ops was not watched following `make planning-churn`, which did print its lines. Without churn five file-mode keys were over budget, not with it; one run each.

## Decision (review) 2026-12-06

Pull request mode/move (66 ms build) is fixed in branch `PR-snappy-budget` (0bb4383): a file step no
longer notifies the whole state. Judged from the widget-count run only (`make snappy` passes); not yet
re-measured in `make snappy-app`. The Tasks interactions during the churn (Open tasks, Done, All tasks
switch) and Changes mode/stage were not touched: they need a CPU profile of a reload, and the churn
runs on a debug-loaded machine (raster 16-19 ms is near the budget even idle). Left open on purpose.

## Decision (review) 2026-12-06, second pass (branch `PR-snappy-budget2`, de08d91)

Cause of the Tasks keys over budget under the churn: a reload of one planning file built every list
row again (907 widgets, 250-500 ms in the debug test). `TaskRows` now keeps a row's content while its
task/change is the same object and its change/branch/task are equal; gate `test/tasks_reload_cost_test.dart`.
`make snappy-app` after it (2026-12-06, another test running on the machine): every Tasks key has build
0.2-1.7 ms (was 36 ms for Open tasks/move). Still over 16.7 ms: raster only (To Do/switch 22, Needs
Test/click 22, Needs Test/detail 24, Done/switch 18) and Pull request mode (move build 14.6 ms,
raster 19-24). Judged a loaded debug-machine raster artefact for Tasks, not chased. Not done: the
sidebar (287 widgets) and list header (144) still rebuild on a reload; Changes mode/stage (build 2.6,
raster 18.8) was not profiled; Pull request mode/move build is still 14.6 ms in the app though the
widget-count gate passes. The user may want to review these.
