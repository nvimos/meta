---
id: TASK-341
title: "release26: implementation plan for the Needs Test queue"
status: To Do
assignee: []
created_date: '2026-12-14'
labels:
  - project:ops
  - planning
  - testing
milestone: release26
milestone_id: m-0
ordinal: 341000
priority: high
---

Planning only (2026-12-14): classification of the release26 `Needs Test` queue. No code was changed
in nvimos-ops, no test was run, no window was opened.

## Summary

- 49 `Needs Test` tasks in milestone release26 (`milestone_id: m-0`):
  - **31 Ops tasks** (this plan's test work): 150, 159, 160, 173, 200, 239, 240, 241, 247, 251,
    254, 255, 264, 266, 268, 269, 270, 271, 272, 273, 274, 275, 276, 277, 278, 298, 302, 303,
    304, 305, 306.
  - **18 non-Ops tasks** (nvim-config side: language support, nvim cleanup, Linux/Windows install),
    listed separately and not planned here: 21, 22, 23, 25, 26, 27, 28, 45, 54, 86, 87, 88, 89,
    90, 91, 92, 93, 116.
- `## Verify` boxes: **94 total** (48 checked, 46 open).
  - Ops: **62 boxes** (45 checked, 17 open).
  - Non-Ops: **32 boxes** (3 checked, 29 open).
  - No `## Verify` section: TASK-150 (6 AC, all checked), TASK-200 (4 AC, 2 open), TASK-45 (1 open
    original note, non-Ops).
- Classification of all 94 Verify boxes: **A = 32, B = 15, C = 47**.
  - Ops (62): **A = 32, B = 15, C = 15**; open Ops boxes (17): **A = 2, B = 6, C = 9**.
  - Non-Ops (32): C = 32 (29 open).
  - Extra boxes outside `## Verify`: TASK-200 AC #3 = B (mouse in the app), AC #4 = C (touchscreen);
    TASK-45 note = C.
- **Can reach Done after the A tests are green: 18 Ops tasks** — 159, 173, 239, 240, 241, 247,
  254, 269, 271, 272, 273, 274, 275, 276, 278, 303, 304, 305. Most already have their A tests on
  main; no new test is needed for these (caveats: 273–276 still have unchecked ACs, TASK-303 AC #3
  is open; see Release order).
- **Cannot reach Done through A tests alone: 13 Ops tasks** — 160, 150, 200, 251, 255, 264, 266,
  268, 270, 277, 298, 302, 306. Reasons: real-window one-off runs (B), feel/reading/user-only checks
  (C), no Mac (255), or missing Verify section (150, 200).
- New lasting tests proposed: 3 (one closes an open box; two are partial coverage for TASK-160).
  No Makefile target is added.

## Per task

Format: boxes / class split (checked+open), then A tests (file, what it proves), B cases (interactive
case and the question it answers), C human items. Boxes already checked are marked `done`; they need
no new work, only a status/record review.

### Ops tasks

- **TASK-159** — 3 boxes: A2 (done), B1 (done), C0. All checked.
  - A: existing tests selecting a temp repo by path / `127.0.0.1:port` still choosing Neovim.
  - B: `verify-no-console-window` already ran (2026-12-09); one-off, ripe for archive.
- **TASK-160** — 5 boxes: A1, B4, C0 (2 open: B).
  - A (partial): `test/editor_wiring_test.dart` (Changes diff line, PR deleted line, Tasks `o`),
    `test/local_editor_open_test.dart` (launcher, revision copy, folder opener, missing program
    message); new proposed `test/tasks_editor_button_test.dart` and
    `test/add_ignore_folder_open_test.dart` cover the mouse wiring only.
  - B (open): extend `verify-local-editor-open` to click the **Open in editor** button with
    `Click-Uia` (answer: the button, not only `o`, starts the editor; a real nvim-qt launch stays
    human); new one-off case for Add and Ignore folder row showing Explorer (Settings, Folders:
    editor). Both need a real-window run by the user.
  - Boxes 1, 3, 5 are checked from the 2026-12-09 runs.
- **TASK-173** — 3 boxes: A3 (all done). Existing fake-crawler/hint state tests, no-Neovim pick,
  hint reorder. Candidate Done.
- **TASK-150** — no `## Verify` section; 6 AC all checked. C (human/review): AC #6 note says the
  error is swallowed and no group shows, vs "shows the error text" — user to confirm or add Verify
  boxes. Existing `test/changes_conflicts_test.dart` covers the mid-merge CONFLICTS group only.
- **TASK-200** — no `## Verify` section; 4 AC, 2 open. A existing: `test/mode_rail_test.dart`
  threshold click/drag both sides, persisted order/hide/reset tests. B (one-off, new case with
  `Drag-Uia`/`RightClick-Uia`): mouse drag reorder, right-click hide, Settings show in the app
  (AC #3). C human: touchscreen tap opens, finger drag reorders (AC #4; no touchscreen automation).
- **TASK-239** — 3 boxes: A2 (done), C1 (done). A: `test/auto_status_test.dart`,
  `test/log_view_test.dart`; C: restart-empty read from `lib/state/log_state.dart` (no storage).
  Candidate Done.
- **TASK-240** — 3 boxes: A3 (all done). `test/tasks_list_wheel_test.dart`,
  `test/repos_view_test.dart`. Candidate Done.
- **TASK-241** — 4 boxes: A3 (done), B1 (done). A: `test/start_screen_test.dart`; B:
  `verify-connect-error` real-window run; README says it stays as the lasting verify case.
  Candidate Done.
- **TASK-247** — 4 boxes: A4 (all done). `test/mode_focus_test.dart` (Alt+] / Alt+[ focus,
  rail click, Settings/Help keys). Candidate Done.
- **TASK-251** — 3 boxes: C3 (all open). C human only: hold Down on the home folder, wheel with
  toggle on, leave open a few minutes (feel/smoothness in the real app; also open AC #3 profile
  p50 < 16 ms). Existing gates already cover the mechanisms: `test/add_ignore_move_cost_test.dart`
  (rebuild count), `test/add_ignore_preview_speed_test.dart` (held-key preview).
- **TASK-254** — 4 boxes: A4 (all done). `test/page_step_test.dart`,
  `test/add_ignore_preview_page_test.dart`. Candidate Done.
- **TASK-255** — 2 boxes: C2 (both open). Mac is gone (`CLAUDE.md`): `make mac-bootstrap` after
  deleting `~/ts` and `make mac-snappy` cannot be run; human/user decision only (blocked).
- **TASK-264** — 3 boxes: A2, B0, C1 (all open: A2, C1).
  - A: new `test/changes_step_preview_test.dart` closes box 1 through the real Shell on real git
    (held Down through changed files, Unified and Split, every diff matches its file).
    `test/add_ignore_preview_speed_test.dart` ('a held key: the preview keeps up with the cursor',
    real files) already covers box 3.
  - A partial for box 2: `test/changes_diff_cache_test.dart` (edit drops that diff; neighbours
    preloaded), `test/changes_stale_diff_test.dart` (stale reconcile cannot paint); optional new
    `test/changes_live_edit_test.dart` adds the on-disk edit-while-shown path. The box stays open
    because "the others stay instant" is a felt/perceived result. C human: confirm instant others
    after editing a shown file.
- **TASK-266** — 3 boxes: B3 (2 done, 1 open). B: box 1 done via `verify-planning-follows`
  (2026-12-09, real window; keep until record/merge verified); box 3 done via
  `make snappy-app churn=0`; **box 2 open**: user runs `make snappy-app` with churn and reads the
  churn write count beside the Tasks timings and whether Tasks keys stay within budget (one-off,
  profile window). Existing widget gate: `test/tasks_reload_cost_test.dart`,
  `test/planning_churn_test.dart`.
- **TASK-268** — 2 boxes done, 1 open: C3 (all human/reading). Two checked by reading links/index;
  open box 3 is an agent trial (ask an agent to update the plan after a change and see it edit the
  area file, not the index) — judgment, no window.
- **TASK-269** — 2 boxes: C2 (both done, reading `CLAUDE.md` budget list and `bugs.md` statuses).
  Candidate Done.
- **TASK-270** — 2 boxes: A1 (done), B1 (open). A: `test/key_drift_test.dart` + analyze passed.
  B (one-off, **no window**: agent-runnable in a worktree/copy): temporarily drop one Help row from
  `lib/ui/key_catalog.dart`, run `tool/test.ps1 test/key_drift_test.dart`, confirm it names the
  key, then revert. This is the only one-off that does not need the user's window.
- **TASK-271** — 1 box: A1 (done). `test/local_backend_parity_test.dart` green with Neovim.
  Candidate Done.
- **TASK-272** — 1 box: A1 (done). Quarantine documented (`CLAUDE.md`, `retry: 2`); one run passed,
  not ten — recorded for what it did. Candidate Done.
- **TASK-273** — 1 box: A1 (done). Existing add-ignore widget/state/move/preview tests. Candidate
  Done (ACs #1–#3 still unchecked in the file).
- **TASK-274** — 1 box: A1 (done). Existing changes view/state tests. Candidate Done (ACs
  unchecked).
- **TASK-275** — 1 box: A1 (done). `workspace_test`, `workspace_reload_test`, `tasks_view_test`.
  Candidate Done (ACs unchecked).
- **TASK-276** — 1 box: A1 (done). Local backend and parity tests. Candidate Done (ACs unchecked).
- **TASK-277** — 1 box: C1 (open). "mode switch, Alt+[/], Changes stage and diff prefetch still
  feel the same" — feel, human only. Existing tests (`mode_focus_test`, changes tests) can run for
  behavior but cannot prove "feel the same".
- **TASK-278** — 2 boxes: A1 (done), C1 (done). A: `test/mode_focus_test.dart` + real-window
  `dirs-gi` / `escape-alt-bracket` run recorded; C: `bugs.md` statuses updated. Candidate Done.
- **TASK-298** — 1 box: C1 (open). "I run it once and read the report" — the user's own run and
  reading/judgment; not an agent test.
- **TASK-302** — 1 box: B1 (open). One-off real-window run by user:
  `make test-interactive case=verify-local-editor-missing`, read the new message. Unit text test
  already on main (`test/local_editor_open_test.dart`); AC #3 stays open until the window case
  reads the new text.
- **TASK-303** — 1 box: B1 (done). `verify-key-tokens` real-window run (check 2026-12-09; page
  up/down effect in a list was not checked). Candidate Done on the Verify box; open AC #3 (rename
  `l` to `right` in the TASK-160 cases) is a small edit, not a window run.
- **TASK-304** — 1 box: B1 (done). Two-run lock verified in a real window (2026-12-09); waiters
  proven without a window. Candidate Done.
- **TASK-305** — 1 box: B1 (done). Two cases then one again in a real window; report/JSON keep
  both. Candidate Done.
- **TASK-306** — 1 box: B1 (open). One-off real-window run by user: two runs of one case in a
  window, then check the second writes `-2` beside `-1` and the first files are untouched. Number
  logic already tried without a window.

### Non-Ops tasks (nvim-config side, not planned here)

All are human/other-repo work (nvim hands-on, external providers, Linux/VM installs, doc review);
no Ops A test applies.

- **TASK-21** — 2 open C: guided `todo-test/zen-modes.md` session, merge branch.
- **TASK-22** — 2 done, 1 open C: try PHP support by hand (react/vitest noted untested).
- **TASK-23** — 1 done, 1 open C: try Go support by hand.
- **TASK-25** — 2 open C: guided `todo-test/wsl-docker.md` session, merge branch.
- **TASK-26** — 2 open C: guided `todo-test/k8s-yaml.md` session, merge branch.
- **TASK-27** — 2 open C: `:CodeCompanionChat` behaviour by hand; ten-turn two-provider chat.
- **TASK-28** — 6 open C: PHP debugging hand checks (DDEV/Xdebug, 7 steps, `:DebugCli`/`:DebugBehat`,
  dap keys, breakpoints; z3 debug splits).
- **TASK-45** — no Verify; 1 open C: write READMEs for genja plugins / cheatsheet current.
- **TASK-54** — 1 open C: try C navigation by hand.
- **TASK-86** — 3 open C: merge PRs, real Debian/Ubuntu/Termux clean install, Linux startup timing.
- **TASK-87** — 1 open C: nvim starts clean, keymaps behave.
- **TASK-88** — 1 open C: nvim starts, `:Lazy` shows no new plugin/missing spec.
- **TASK-89** — 1 open C: read Layout paragraph in readme.
- **TASK-90** — 1 open C: agree `lua/genja/ui/` stays.
- **TASK-91** — 1 open C: agree the three remaining F2 readmes.
- **TASK-92** — 1 open C: `:CheatsheetGenerate` works; decide `zexp.lua` archive.
- **TASK-93** — 1 open C: agree root readme set.
- **TASK-116** — 2 open C: read `bootstrap.ps1 -WhatIf` / `bootstrap.sh --dry-run` output; clean
  Windows VM + isolated `NVIM_APPNAME` profile.

## Test plan

Rules: a test file per change; no new Makefile target; run only narrow files through
`tool/test.ps1` when asked; temp dirs via `keepForCleanup`, `Prefs.baseOverride` for prefs; real git
through the local backend in widget tests (`makeRepo()`, `test/support/local_temp_repo.dart`), real
I/O only in `tester.runAsync`, fixed `pump(duration)` (no `pumpAndSettle`); no window opens here.

New files (write only, do not run now):

1. **`test/changes_step_preview_test.dart`** — TASK-264 box 1 (closes it), box 2 partial.
   - Group: `Changes: holding Down shows each file's diff, Unified and Split`.
   - Setup: `makeRepo()` real git with ~8 changed files, each with a unique diff marker; real
     `Shell` + local backend (or `Session` + Changes view as in `snappy_files_test.dart`), prefs
     override to `keepForCleanup` temp folder.
   - Steps: open Changes; focus the CHANGES list; send Down key events held ~33 ms apart through
     every file; wait with `until()` for the diff of the selected file; assert the diff pane shows
     that file's marker and never the previous file's after settle; press `v` for Split and repeat;
     toggle back. Assert selection, diff text markers, no stale diff.
   - Reuse: `makeRepo`, `local_changes_test.openLocal`, `session_test.until`, `snappy_files_test`
     fixture pack/unpack. Not a duplicate: `snappy_files_test` counts widgets, `changes_view_test`
     covers tooltips, `changes_stale_diff_test` is a state-level reconcile test, none walks every
     file in both layouts checking diff content per step.
   - Cost: 10–20 s (real git + Shell).
2. **`test/tasks_editor_button_test.dart`** — TASK-160 box 2 partial (box stays open).
   - Group: `Tasks: the Open in editor button starts the editor with the file and line 1`.
   - Setup: temp repo `makeRepo` with one task file, real Shell/Tasks view, injected fake editor
     launcher (same pattern as `test/editor_wiring_test.dart`), prefs override.
   - Steps: select task, find the "Open in editor" button, tap with the mouse pointer; assert the
     fake launcher was called once with absolute path and line 1; assert `o` still does the same
     (existing) and button shows pointer/tooltip.
   - Reuse: helpers from `editor_wiring_test.dart`/`local_editor_open_test.dart`. Partial only:
     real nvim-qt launch cannot be a widget test.
   - Cost: 5–8 s.
3. **`test/add_ignore_folder_open_test.dart`** — TASK-160 box 4 partial (box stays open).
   - Group: `Add and Ignore: a folder row opens through the configured folder opener/editor`.
   - Setup: temp repo with a directory row, real Shell/Add and Ignore view, Settings Folders set
     to editor (nvim-qt stand-in), injected fake launcher; prefs override.
   - Steps: click a folder row; assert launcher received the folder path; also click with the
     system-opener setting and assert the opener was called. Exhaustive opener details already in
     `local_editor_open_test.dart`; this adds the row-click wiring.
   - Cost: 5–8 s.
4. **`test/changes_live_edit_test.dart`** (optional A-partial for TASK-264 box 2) — real repo via
   local backend, Changes view on a shown file; edit that file on disk inside `runAsync`; `until`
   diff updates; assert the neighbour file's diff is still served from cache (no extra diff read).
   Reuse `changes_diff_cache_test.dart` / `changes_stale_diff_test.dart` patterns. Cost 10–20 s.
   Does not close box 2 ("others stay instant" is feel).

Existing A tests to run (narrow files, when asked) and reuse — no new code expected:

- `test/editor_wiring_test.dart`, `test/local_editor_open_test.dart` (TASK-160 wiring/messages)
- `test/mode_focus_test.dart`, `test/mode_rail_test.dart`, `test/start_screen_test.dart`
- `test/tasks_list_wheel_test.dart`, `test/repos_view_test.dart`, `test/page_step_test.dart`,
  `test/add_ignore_preview_page_test.dart`
- `test/add_ignore_move_cost_test.dart`, `test/add_ignore_preview_speed_test.dart` (TASK-251/264)
- `test/changes_diff_cache_test.dart`, `test/changes_stale_diff_test.dart`, `test/changes_conflicts_test.dart`
- `test/key_drift_test.dart` (TASK-270), `test/local_backend_parity_test.dart` (TASK-271)
- `test/tasks_view_test.dart`, `test/workspace_test.dart`, `test/workspace_reload_test.dart`,
  `test/local_backend_test.dart`, `test/local_changes_test.dart`, `test/local_mode_test.dart`
- `test/auto_status_test.dart`, `test/log_view_test.dart`, `test/planning_churn_test.dart`,
  `test/tasks_reload_cost_test.dart`, `test/snappy_files_test.dart` (snappy gate on Changes/Add and
  Ignore/Pull request), `test/key_drift_test.dart`.

One-off mutation check (agent, no window): TASK-270 box 2 — in a scratch git worktree of ops, remove
one Help row from `lib/ui/key_catalog.dart`, run
`pwsh -NoProfile -File tool/test.ps1 -Flutter C:/tools/flutter/bin/flutter.bat test/key_drift_test.dart`
(expect red naming the key), revert and remove the worktree. Cost ~30 s. Retire immediately; result
goes in TASK-270.

Order of work: (1) write the 3 new widget test files + optional live-edit test; (2) when the user
asks, run narrow files through `tool/test.ps1` and record results/boxes; (3) mutation run for
TASK-270; (4) hand over B/C items to the user; (5) retire passed one-off cases. Rough cost of all
new code: ~30–48 s added test time across four files, plus one ~30 s mutation run.

## Release order

- **Phase 1 — A tests, no window (agent):** add `changes_step_preview_test.dart` (and optionally
  the two TASK-160 partial tests + `changes_live_edit_test.dart`); run them and the narrow existing
  suites through `tool/test.ps1` when the user asks; run the TASK-270 mutation check in a scratch
  worktree. Record results in tasks/ACs; tick only boxes actually covered.
- **Phase 2 — Done after A is green (no window):** 18 Ops tasks with no open Verify/AC boxes:
  159, 173, 239, 240, 241, 247, 254, 269, 271, 272, 273, 274, 275, 276, 278, 303, 304, 305 (after
  user confirms records; TASK-273–276 have unchecked ACs to review, TASK-303 AC #3 is a one-line
  case edit). Retire already-passed one-off verify cases into `tool/interactive/archive/` with
  dates in its README (`verify-no-console-window`; consider `verify-key-tokens` once TASK-303 is
  closed); keep `verify-connect-error` (lasting) and `verify-planning-follows` until TASK-266's
  remaining box is settled; keep `verify-local-editor-*` for the TASK-160/302 follow-ups.
- **Phase 3 — B, user's real-window runs (one-off, then retired):** extend
  `verify-local-editor-open` with `Click-Uia` for the Tasks button; add one-off cases for Add and
  Ignore folder row (TASK-160), Changes edit-while-shown (TASK-264 box 2 checkable part), and run
  `verify-local-editor-missing` (TASK-302), `make snappy-app` with churn (TASK-266 box 2), and one
  case twice for numbering (TASK-306). TASK-200 mouse case with `Drag-Uia`/`RightClick-Uia`. Each
  is run by the user; on pass record in the task and archive the one-off case.
- **Phase 4 — C, human only:** TASK-251 home-folder feel/profile (and AC #3); TASK-255 Mac tasks
  (blocked, Mac gone — decide); TASK-264 box 2 "others stay instant" feel; TASK-268 agent plan-edit
  trial; TASK-277 "feel the same"; TASK-298 user runs and reads report; TASK-200 touchscreen AC #4;
  TASK-150 review (no Verify section, all AC checked); all 18 non-Ops tasks handled separately.

## Open questions for the user

1. **Mac tasks (TASK-255).** The Mac is gone, so both Verify boxes are blocked. Recommendation:
   close TASK-255 as not applicable / drop the two boxes; alternative is to leave it blocked until
   a Mac runner exists. Decision?
2. **Non-Ops tasks (18: nvim-config).** They sit in release26 `Needs Test` but need nvim hands-on,
   external providers, or Linux/VM installs. Recommendation: leave them out of the Ops test pass
   and handle them in a separate nvim-config pass or move them out of release26. Decision?
3. **TASK-150 and TASK-200 (no `## Verify` section).** TASK-150 has all 6 AC checked (candidate for
   Done, but AC #6's note contradicts "shows the error text" — confirm what is expected).
   TASK-200 has 2 open ACs (mouse check B-case possible, touchscreen human). Recommendation: close
   TASK-150 on review; add Verify boxes to TASK-200 (or treat AC #3/#4 as its Verify) and run a
   mouse case. Decision?
4. **TASK-277 ("feel the same").** Recommendation: run the existing changes/shell tests as
   behavior evidence, ask the user for one quick feel spot-check, then close; alternative is to
   keep it open as a human feel check. Decision?
5. **New A tests scope.** Only `changes_step_preview_test.dart` closes an open box (TASK-264 box 1);
   the two TASK-160 widget tests only prove mouse wiring already covered in part by stand-in tests,
   and TASK-160 still needs a real-window run for real nvim-qt/Explorer. Recommendation: add the
   TASK-264 test and the TASK-270 mutation run now; add the TASK-160 partial tests only if you want
   the wiring pinned before the window runs. Write both TASK-160 tests anyway? Decision?
6. **TASK-303 AC #3 and TASK-306 AC #4.** TASK-303 AC #3 is a tiny wording edit (`l` → `right`) in
   the TASK-160 cases; TASK-306 AC #4 says the README part is done and the "plan for keeping
   results" is for later. Recommendation: do the TASK-303 edit with the TASK-160 case work and
   leave TASK-306's future plan as noted. Decision?
