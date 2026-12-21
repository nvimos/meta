# ops: polish 2026

Tags: ops, ui, performance
Status: In Progress (backlog TASK-241 to TASK-248, TASK-250 to TASK-252, TASK-254, TASK-264 to TASK-266, TASK-423, TASK-424)
Milestone: release26
Milestone-Id: m-0

## Why

The small fixes made while using Ops every day came in as loose tasks, one per annoyance, with
nothing tying them together. This change groups them: the polish that has to land before the 2026
release, so what is done and what is left reads in one place.

## Subtasks

- TASK-241: Esc toggles the Repos start screen, which works from the keyboard (Needs Test)
- TASK-242: `?` opens Help where `/` focuses a field (Done; verified 2026-12-09 by verify runs
  with real keys; Repos from its list by a widget test only)
- TASK-243: a Tags toggle adds tags to the Pull request pickers (Needs Test)
- TASK-244: the Preview button toggles rendered and raw (Needs Test)
- TASK-245: Windows-only tests skip on macOS and Linux (To Do)
- TASK-246: moving the selected file (stage, unstage, add, ignore) selects its neighbour (Done)
- TASK-247: a mode switch gives the keys to the mode, where they were when it was left (Needs Test)
- TASK-248: the Active Directory header across the top, right of the rail (Done)
- TASK-250: the repository watcher skips what git ignores, and History reloads only when the
  history moved (Done)
- TASK-251: the home folder stays snappy: Add and Ignore moves, status refreshes, a profile run on
  it (Needs Test)
- TASK-252: snappy checks for Changes, Add and Ignore and Pull request on a randomized file-list
  fixture (Needs Test); a long-history fixture for History comes later
- TASK-254: Page Up / Page Down scroll a page less one item, so the last row seen stays on screen
  (In Progress)
- TASK-264: the Changes diff shows at once when the cursor moves: no git for an untracked file, one
  batched diff for the list, a cache, the selection notified on its own (To Do)
- TASK-265: column labels above every Tasks list; a click on one sorts by that column, a second
  click reverses (In Progress)
- TASK-266: a churn script ticks checkboxes in the planning files at random while `make snappy-app`
  measures the Tasks mode (In Progress)
- TASK-423: every element the debug bar can name has a descriptive label (the commit strip of
  Pull request is unnamed today), and CLAUDE.md carries the rule (To Do; scheduled in
  `away-tasks.md`)
- TASK-424: a debug bar button panel (a 3x3 grid of slots) with a hover-mode toggle: the hover
  label names the element under the mouse, beside the focus label (To Do)

## TASK-250: a busy folder makes Ops reload all the time

I open my home folder in Ops. In History the refresh indicator spins every couple of seconds, and
the app feels heavy. The home folder is a git repository (my dotfiles), and its `.gitignore` drops
most of it, `AppData/` among them. But the watcher sees every write under it: browsers, Claude, Ops'
own state file. Every one of them reloads History, Pull request, Changes and Tasks.

What was found (2026-12-02):

- `RepoWatcher` (`lib/local/repo_watcher.dart`) takes an `ignored` callback, but nothing passes one:
  `LocalBackend.watch` makes `RepoWatcher(root)` bare. Only the fixed `quietFolders` (`build`,
  `node_modules`, ...) are left out, so `AppData/` counts as work
- every flush becomes one `git` event, and `Session.gitChanged` bumps for it whatever it says:
  `paths` only, no `refs`, no `index`
- History (`HistoryState._onGit`) and Pull request (`PrState`) reload on every bump, though a
  working-tree file never changes the log or the branches; the status store and the Tasks
  workspace reload too
- possibly a loop: Ops writes `%APPDATA%/nvimos/state.json`, which is inside the watched home
  repository, and a reload that saves prefs writes it again (not confirmed)

The fix, in order of payoff:

1. History and Pull request listen to `refs` (and `index` where it matters), not to every
   `gitChanged`: a write in the working tree doesn't reload the log. This alone stops the spinner.
2. The watcher drops paths git ignores. A cheap check per event, not one `git check-ignore` per
   file: ask git once which folders are ignored (`git ls-files --others --ignored --exclude-standard
   --directory`, or `check-ignore --stdin` on a burst's folders, cached per folder), refreshed when a
   `.gitignore` changes; an ignored folder is also not walked on Linux, where every folder gets a
   watch of its own.
3. A burst whose paths are all ignored or quiet raises no event at all.

The Neovim backend gets its hints from the relay; it gets the same rule there (no reload of the log
for a working-tree write) if it shows the same spinning.
