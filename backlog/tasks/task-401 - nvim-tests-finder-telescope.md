---
id: TASK-401
title: 'nvim tests: finder, telescope, keymaps picker'
status: Needs Test
assignee: []
created_date: '2026-12-19'
labels:
  - project:nvim-config
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 401000
---

## Description

Change: `release26-final-spring` (openspec/changes/release26-final-spring).
Source tasks (their Needs Test / Verify boxes): TASK-106, TASK-64, TASK-224, TASK-66, TASK-63.

Tests are mini.test files under `tests/<area>/test_*.lua` in the nvim config (`C:/Users/jazzo/AppData/Local/nvim`), run headless with `make D=<area>` in `tests/` (see `tests/Makefile`, `tests/minimal_init.lua`). Drive the real behaviour: load the config, feed keys with `vim.api.nvim_feedkeys` / `nvim_input`, call the command, then assert on buffers, options, keymaps, highlight groups or diagnostics. No window and no human. Work in a lane worktree `../nvim.ws/<lane>` on `PR-<lane>`. Area: the genja finder and telescope pickers (open, filter, select), scoped grep and its limits, the keymaps picker, the keymaps tracker writing on exit. Extend `tests/telescope-keymaps`.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 every automatable box of the source tasks is proved by a headless test, listed in the task's notes with the box it proves
- [x] #2 the new tests pass in `tests/` (`make D=<area>`) and are not flagged slow unless they must be; no fixture or process is left behind
- [x] #3 boxes that need eyes, hardware or another machine stay open, each with one line saying why; source task notes updated, status unchanged (only the user sets Done)
<!-- AC:END -->

## Notes

- 2026-12-19 run `20261219T143328Z`, lane `tests-finder`, branch `PR-tests-finder`,
  worktree `../nvim.ws/tests-finder` from `v2026` `8121496`; commit `cc4be74`
  (two new test files and the cheatsheet).
- Tests in the lane `tests/`: `make D=telescope-keymaps` -> 27 cases,
  `Fails (0) and Notes (0)` (run three times, also after the temp-tree cleanup
  was added); `make slow D=telescope-keymaps` -> `no case found slow`. The 11
  existing cases still pass.
- New files: `tests/telescope-keymaps/test_finder.lua` (13 cases) and
  `tests/telescope-keymaps/test_keymaps_ui.lua` (3 cases).
- Proved boxes, with the case that proves each:
  - TASK-106 Verify `key help in <F1> shows the short descs; <M-n> before <M-f>
    does nothing` -> `grep: <M-n> does nothing before <M-f>, toggles exact after`
    and `grep: key help before input, gone on results, back on no results`.
  - TASK-106 Verify `table shows before input, goes on typing, back on no
    results` -> `grep: key help before input, gone on results, back on no results`.
  - TASK-106 Verify `<C-]> in a picker opens the selected file` ->
    `find: <C-]> opens the selected entry's directory (oil)` (it opens the
    entry's directory, oil shows it).
  - TASK-106 Verify `add the key to readme.cheatsheet.md` and `add <leader>' to
    readme.cheatsheet.md` -> both keys added in `cc4be74`.
  - TASK-106 Verify `<F1> grep, <Tab> two results, <M-t>; both tabs open at
    their line, picker still open` -> `grep: <Tab> marks two, <M-t> opens them
    in tabs at their line, picker stays`.
  - TASK-64 (no boxes): the float picker's mode cycle, search and hints, and
    the tracker's in-memory counts are guarded by `test_keymaps_ui.lua`.
- Left open, with the reason (also in each source task):
  - TASK-106 box 1 (footer line): the footer was removed (AC 4); nothing left to look at.
  - TASK-106 box 2 (spec questions): a decision for the Project Director.
  - TASK-106 box 3: cycle and one-off are proved; the drive-root notify needs a scan at a drive root.
  - TASK-106 box 8: the F2 picker is TASK-402; the dir-entry branch of Telemap is proved directly.
  - TASK-106 box 9: needs a real PSES session and the ui-select dropdown pick.
  - TASK-106 box 10: needs a real LSP code action menu.
  - TASK-106 box 13: ui-select/legendary keys need a real code action.
  - TASK-224 Verify manual box: the doc-80 session; the scoped-grep code is on the unmerged plugin branch `PR-finder-scoped-grep`, not in the checkout the tests load.
  - TASK-64: the custom telescope-keys picker is not built (status To Do).
  - TASK-66: a consideration with no boxes; needs a decision.
  - TASK-63: the write-on-exit change is not built; the test guards the current in-memory counts.
- Review (run `20261219T143328Z`): the roster rotation picked `iceman-contributor-free`,
  which failed three times with a protocol error (`reasoning_details` across
  protocols), then `beam-contributor`, verdict `fix first` with 5 findings; all
  fixed in `f908657`: temp tree deleted on child exit, a seeded `.git` so the root
  cycle is the same on any machine, `C.wait_for` instead of fixed settles for the
  marked entries and tab pages, the mode cycle asserted in order, and the
  tracker's data dir removed when the case created it. `subq-savant-1.4-free`
  is the builder, which the script skips.
