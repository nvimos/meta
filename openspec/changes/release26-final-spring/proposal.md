# release26-final-spring: close the open tests before the 2026 release

Tags: release26, tests, nvim-config, ops, away
Status: In Progress (backlog TASK-396 to TASK-416)
Milestone: release26
Milestone-Id: m-0

## Why

About 126 tasks sit at Needs Test and about 740 boxes are open, in the nvim config and in
Ops. Most of those boxes are hand checks that a script can do: a headless Neovim can load the
config, press keys and read buffers, options and highlight groups; Ops has widget tests,
`TestNvim` and a real-window harness (`tool/interactive/`). This change breaks the clean-up
into tasks small enough for an unattended agent run (`make away-resume`), so the user comes back
to evidence instead of a list.

## Decisions (the user, 2026-12-19)

- Cursor-size tooltips (TASK-210) are fine: closed, reopen later if needed.
- Markdown, HTML and PDF previews are fine (used by hand): TASK-202 #4 and TASK-206 #1 ticked.
- "Install on Lumix" means Linux: test it in WSL (distro `alma`) and rerun the suite there.
- Write the headless tests for the nvim config; automate what can be automated; verify what can
  be verified; commit and test as you go.
- Run it through away: an `away-resume` target in Ops, scheduled; a timer checks every 40 minutes
  for progress or a loop and cancels the job on a loop.

## Recommendations (not decisions)

- Real-window runs (`make test-interactive`, `shots-live`) take the keyboard. The agent writes and
  lists those cases but leaves the run boxes `(blocked: ...)` until the user says go. The CLAUDE.md
  rule is that an agent starts them only when the request names them.
- The agent never sets a task to Done; only the user does ("Done once the user says it works").
- Two agents at most at once (one Ops job, one nvim-config job).

## Subtasks

nvim config (headless tests, `tests/<area>/test_*.lua`)
- TASK-397: lint and diagnostics
- TASK-398: LSP, treesitter, languages
- TASK-399: markdown editing, conceal, folds, colors
- TASK-400: gitsigns, diffview, oil, start dirs
- TASK-401: finder, telescope, keymaps picker
- TASK-402: F2 menu, which-key, option toggles, winbar, Ops commands
- TASK-403: terminal, shells, sessions
- TASK-404: color adjustments
- TASK-405: startup time and lazy loading
- TASK-406: install on Linux in WSL and rerun the suite

Ops
- TASK-396: the `away-resume` target, prompt and task list (built by the main session)
- TASK-407: remote branches in the picker, Changes and Pull request
- TASK-408: remote branches in History
- TASK-409: Settings search, page keys, per-project rail
- TASK-410: History stack view, unmerged map, hooks opt-in
- TASK-411: sweep the other Needs Test tasks
- TASK-412: full suite and analyze

Both
- TASK-414: the Ops test-verify suite (built by the main session)
- TASK-415: the nvim verify group (built by the main session, branch PR-verify-suite)
- TASK-416: move and tag the proving tests the builders wrote
- TASK-413: report for the user

## Method

- A box is proved by a test or a report, named in the task's notes. A box with no way to prove it
  stays open with one line saying why.
- Tests run with timeouts (3 minutes a test, 25 for a full suite), one file at a time while
  iterating, and leave nothing behind.
- Work happens in lane worktrees; commits are per feature, with the task and proposal marks.
