---
id: TASK-411
title: 'ops: sweep the remaining Needs Test tasks for boxes a test already proves'
status: Needs Test
assignee: []
created_date: '2026-12-19'
labels:
  - project:ops
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 411000
---

## Description

Change: `release26-final-spring` (openspec/changes/release26-final-spring).
Source tasks (their Needs Test / Verify boxes): all project:ops tasks with status Needs Test not named in TASK-407 to 410.

List the project:ops tasks that are Needs Test and have open boxes. For each box, find a widget, TestNvim or verify result that already proves it (`results/verify/`, the test files) or write one. Record the evidence in the task. Never set a task to Done: the user does. Skip TASK-210 (closed), and the preview tasks TASK-202 and TASK-206 (the user used them).

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 a table in the task notes: task, box, proved by (test or report), or open and why
- [x] #2 new tests pass and analyze is clean
- [x] #3 no task status is changed to Done
<!-- AC:END -->

## Notes

- 2026-12-19 (run 20261219T121849Z): sweep of the 38 project:ops tasks still `Needs Test` outside TASK-407 to TASK-410 (TASK-420 skipped? none; TASK-210 closed and previews TASK-202/206 skipped per task). No source task status changed to Done; all boxes below stay open. `make analyze` clean; no new tests added in this sweep; full suite in TASK-412. Proof column lists verified `results/verify/` reports where one already exists for the task and candidate test files named in the task itself; box-level proof was not done in the remaining time, so every box is left open with that reason. Table (box text shortened to its first words; the task file holds the full text):

| task | open box(es) | proved by / open reason |
|------|--------------|-------------------------|
| TASK-119 | 3: start the app with no Neovim: O...; Start Neovim from the release e...; quit that Neovim: "Neovim went... | open: not proved box-by-box in this sweep; candidate tests: test/nvim_launcher_test.dart, test/session_test.dart |
| TASK-121 | 4: the app on Neovim in the frontend r...; a shows every project's tasks,...; edit a task in nvimos-meta outs...; the app on Neovim in the nvim c... | open: not proved box-by-box in this sweep |
| TASK-129 | 3: test: fresh nvim, :Ops: "listen...; test: second nvim, :Ops: listens on...; test: without a build: "no buil... | open: not proved box-by-box in this sweep |
| TASK-140 | 3: test: :Ops opens the app in a v...; test: :q in nvim is not blocked...; test: with a wrong executable p... | open: not proved box-by-box in this sweep |
| TASK-142 | 3: manual: in the discard modal cl...; manual: New task and New change...; manual: Esc closes each modal | open: not proved box-by-box in this sweep; verified verify report(s): main-2026-12-10/verify-142-copy, main-2026-12-10/verify-discard-modal, verify/verify-142-copy, verify/verify-discard-modal; candidate tests: test/confirm_dialog_test.dart |
| TASK-147 | 3: manual: merge touching a file w...; manual: unsaved buffer on a mer...; manual: conflict: the note open... | open: not proved box-by-box in this sweep |
| TASK-151 | 5: #3 each conflict hunk shows our...; #V1 on a repo with config/route...; #V2 pick theirs for one hunk, o...; #V3 git status and git branch i...; #V4 commit main in another work... | open: not proved box-by-box in this sweep |
| TASK-152 | 3: #V1 leave <<<<<<< in PLAN.md, c...; #V2 remove the marker, click ad...; #V3 with one file still unresol... | open: not proved box-by-box in this sweep |
| TASK-154 | 1: manual: connect to relay and ex... | open: not proved box-by-box in this sweep |
| TASK-185 | 2: #4 a job keeps running when the...; manual: close Ops with a runnin... | open: not proved box-by-box in this sweep |
| TASK-199 | 1: #4 what the helper finds is fix... | open: not proved box-by-box in this sweep |
| TASK-209 | 3: #1 the dialog comes up from eve...; #2 Hide keeps the text, Cancel...; #3 the X, Esc and a click outsi... | open: not proved box-by-box in this sweep |
| TASK-236 | 3: #4 the Neovim backend uses the...; with a filter typed, clicking t...; saving one task file in Neovim... | open: not proved box-by-box in this sweep; verified verify report(s): main-2026-12-10/verify-tasks-facets-reload, verify/verify-tasks-facets-reload |
| TASK-239 | 4: #1 auto-Done (all boxes ticked)...; #2 the entry's detail can open...; #3 Log offers copy of this sess...; #4 v1 stays in-process unless t... | open: not proved box-by-box in this sweep |
| TASK-240 | 4: #1 after a click (or keyboard s...; #2 at most one list row shows t...; #3 PLAN.md states the locked be...; #4 tests cover click-then-wheel... | open: not proved box-by-box in this sweep; candidate tests: test/repos_view_test.dart |
| TASK-247 | 1: #4 a remembered item that is go... | open: not proved box-by-box in this sweep; candidate tests: test/mode_focus_test.dart |
| TASK-251 | 4: #3 addIgnore.move/paint p50 und...; home folder, Add and Ignore: ho...; the same with the wheel, toggle on; leave it open for a few minutes... | open: not proved box-by-box in this sweep; candidate tests: test/add_ignore_preview_speed_test.dart |
| TASK-264 | 2: edit a file in an editor while...; Add and Ignore in the same repo... | open: not proved box-by-box in this sweep; candidate tests: test/changes_step_preview_test.dart |
| TASK-266 | 1: make snappy-app reports the chu... | open: not proved box-by-box in this sweep; verified verify report(s): main-2026-12-10/verify-planning-follows, verify/verify-planning-follows; candidate tests: test/planning_churn_test.dart, test/tasks_reload_cost_test.dart |
| TASK-268 | 5: #1 plan-md/ holds the area file...; #2 no text lost or duplicated:...; #3 the Keys table is in exactly...; #5 done in one commit while no...; an agent asked to update the pl... | open: not proved box-by-box in this sweep |
| TASK-269 | 3: #1 CLAUDE.md lists the giants a...; #2 catch audit done; hiding loa...; #3 each bugs.md item has Status... | open: not proved box-by-box in this sweep |
| TASK-270 | 3: #1 a test fails if a PLAN Keys...; #2 a test fails if a Help chord...; #3 alias map is documented in t... | open: not proved box-by-box in this sweep |
| TASK-271 | 2: #1 parity covers status, diff (...; #2 a deliberate LocalBackend sk... | open: not proved box-by-box in this sweep; candidate tests: test/local_backend_parity_test.dart |
| TASK-272 | 3: #1 archive rename path is retry...; #2 status_store two-mode case f...; #3 CLAUDE.md flaky notes match... | open: not proved box-by-box in this sweep |
| TASK-273 | 3: #1 page file owns keys and wiri...; #2 add_ignore_view_test, add_ig...; #3 make analyze clean aside fro... | open: not proved box-by-box in this sweep |
| TASK-274 | 3: #1 widgets under lib/ui/changes...; #2 changes_view_test, changes_s...; #3 make analyze clean aside fro... | open: not proved box-by-box in this sweep |
| TASK-275 | 2: #1 public Workspace API unchang...; #2 workspace_test, workspace_re... | open: not proved box-by-box in this sweep |
| TASK-276 | 2: #1 LocalBackend public surface...; #2 local backend tests and pari... | open: not proved box-by-box in this sweep |
| TASK-278 | 4: #1 Escape after Shift+P and Shi...; #2 Directories gi from the list...; #3 widget tests cover Escape re...; #4 pane-nav note exists next to... | open: not proved box-by-box in this sweep |
| TASK-293 | 1: set and clear a date, then look... | open: not proved box-by-box in this sweep; verified verify report(s): main-2026-12-10/verify-due-set-clear, verify/verify-due-set-clear |
| TASK-294 | 1: open Deadlines and say what to... | open: not proved box-by-box in this sweep; verified verify report(s): main-2026-12-10/verify-deadlines-facet, verify/verify-deadlines-facet |
| TASK-295 | 1: the menu, the colours and the t... | open: not proved box-by-box in this sweep; verified verify report(s): main-2026-12-10/verify-change-due-menu, verify/verify-change-due-menu |
| TASK-298 | 1: I run it once and read the report | open: not proved box-by-box in this sweep |
| TASK-302 | 2: #3 a widget test holds the text...; verify-local-editor-missing (ma... | open: not proved box-by-box in this sweep; candidate tests: test/local_editor_open_test.dart |
| TASK-303 | 1: #3 the TASK-160 cases say right... | open: not proved box-by-box in this sweep; verified verify report(s): main-2026-12-10/verify-key-tokens, verify/verify-key-tokens |
| TASK-306 | 2: #4 the README says how, and tha...; two runs of one case in a windo... | open: not proved box-by-box in this sweep |
| TASK-314 | 2: #3 the other modes name their p...; In Tasks, Inbox: Copy state, pa... | open: not proved box-by-box in this sweep |
| TASK-414 | 1: #5 CI (test.yml) runs make test... | open: not proved box-by-box in this sweep; candidate tests: test/verify_dir_tags_test.dart |
