# Plan files named for what they own

Tags: ops, docs, plan
Status: Proposed (2026-12-10). Not before the pending merges are in: the `PR-ti4-*` and `PR-ti5-*`
branches and `PR-history-lanes` edit `plan-md/` too, and a move under them makes every one of those
merges a conflict.
Backlog: TASK-307.

## Why

`plan-md/` has fourteen files named after a word each: `window.md`, `history.md`, `style.md`,
`keys.md`. The word does not say what kind of thing the file describes, or how far it reaches.
`history.md` holds four sub views (Graph, Unmerged, Lanes, Worktrees) and the range and filters
they share; `pull-request.md` holds the pickers, the file tree, the diff views Changes shares and
the whole merge flow; `tasks.md` mixes the screens of the Tasks mode with how Backlog.md and OpenSpec
files are parsed and written. To find where a rule lives I open the files and search.

TASK-268 split one big `PLAN.md` into these files. This change takes the next step: a file's name
says what it owns, so the list of files reads as a map of the app.

## The idea

A file name is a prefix for the kind of thing, then the path to it as I reach it in the app: the
mode, then the sub view, then the element.

| prefix | for |
|---|---|
| `ui-` | something on screen: the window, a mode, a sub view, a bar |
| `ui-shared-` | something on screen that several modes use (the diff views) |
| `input-` | keys and the mouse across modes |
| `look-` | colours, type, spacing, the row rules |
| `data-` | the files and formats the app reads or writes |
| `code-` | where the code lives and how it fits together |
| `check-` | how things are tested and verified |
| `meta-` | not normative: decisions, the icon's story |

No numbers. The rail can be reordered, so a number in a name would go stale; the index table in
`PLAN.md` lists the files in the rail's default order instead.

Where a file holds several sub views or a part that is not UI, it is split, and the text moves to
the file that owns it. Every link to a plan file is updated in the same change.

## What I see

Ana wants to know why the Unmerged map leaves out a branch. Today she opens `history.md`, scrolls
past the graph, the range and the filters. After this change she opens
`ui-mode-history-unmerged.md`, which holds only the map.

Ben changes how a milestone file is written. Today that is somewhere in `tasks.md`, between the
sort order and the inbox. After this change it is in `data-backlog-openspec.md`, and `ui-mode-tasks.md`
only says what the screen shows.

Cleo adds a key to Changes. The key table is `input-keys.md`, whose name says it is not a mode;
`test/key_drift_test.dart` reads it from there.

## The files

| now | after |
|---|---|
| `window.md` | `ui-window.md` (layout, the start screen), `ui-window-mode-rail.md`, `ui-window-status-bar.md`, `ui-window-debug-bar.md` |
| `pull-request.md` | `ui-mode-pull-request.md` (pickers, commits, file tree), `ui-mode-pull-request-merge.md` (merge, overlap, the merge worktree) |
| diff views, in `pull-request.md` and `changes.md` | `ui-shared-diff-views.md` (Unified, Split, Merge, the view bar) |
| `changes.md` | `ui-mode-changes.md`, `ui-mode-changes-branch-switcher.md`, `ui-mode-changes-commit.md` |
| `add-and-ignore.md` | `ui-mode-add-ignore.md`, `ui-mode-add-ignore-ignore-dialog.md` (the dialog and the Ignore panes) |
| `history.md` | `ui-mode-history.md` (the view bar, range, filters), `ui-mode-history-graph.md`, `ui-mode-history-unmerged.md`, `ui-mode-history-lanes.md`, `ui-mode-history-worktrees.md` |
| `tasks.md` | `ui-mode-tasks.md` (lists, detail, sorting, inbox, deadlines), `data-backlog-openspec.md` (parsing, edits, milestone files, front matter) |
| `repos.md` | `ui-mode-repos.md` |
| `settings.md` | `ui-mode-settings.md`; where each value is saved moves to `data-settings-state.md` |
| `keys.md` | `input-keys.md` |
| `style.md` | `look-style.md` |
| `architecture.md` | `code-architecture.md` |
| `testing.md` | `check-testing.md` |
| `decisions.md` | `meta-decisions.md` |
| `app-icon.md` | `meta-app-icon.md` |

Log and Help have no file today; they get `ui-mode-log.md` and `ui-mode-help.md` only if there is
text that belongs there (now in `window.md` or `PLAN.md`), not as empty files.

## Technical

- one commit in Ops, made with `git mv` for the renames, so history follows each file; a split
  moves text with `git mv` to the main successor and new files for the rest
- the split keeps every rule's wording; a section that moves gets a one-line pointer only where
  another file's text names it ("see Status bar" becomes the file name)
- fold markers (`<!-- {{{ -->`) and the topic-line list style stay as they are; each file keeps its
  "Part of PLAN.md. This file owns …" line, rewritten for its new scope
- references to update (counted 2026-12-10; count again before the move, the pending merges add
  some):
  - Ops: `PLAN.md` (the index table and links, 15), `CLAUDE.md` (3), `.claude/skills/update-plan/SKILL.md`
    (5), `Makefile` (1), `README.md` (1), `lib/local/editors.dart`, `lib/tasks/markdown.dart`,
    `lib/ui/key_catalog.dart` (1 each, comments or paths), `test/key_drift_test.dart` (5: it reads
    the Keys tables, so a missed path fails the test)
  - nvimos-meta: open tasks and changes that link a plan file (`agentic-planning`,
    `ops-history-lanes`, TASK-299 at the time of writing); archived and done ones keep their old
    links, they describe what was
  - the user-level skill `update-plan` (`~/.claude/skills/update-plan`) if it names files
- check: `git grep` for every old name finds nothing outside archived records; every
  `plan-md/<file>` link in the repo resolves; `test/key_drift_test.dart` passes; `make analyze`
