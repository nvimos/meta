---
id: TASK-160
title: 'local mode opens files in the chosen editor, folders with the system'
status: Needs Test
assignee:
  - claude
created_date: '2026-11-19'
labels:
  - project:ops
  - purrage
dependencies:
  - TASK-159
ordinal: 160000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

In a local folder (no Neovim, no relay) the editor actions open the editor chosen in Settings
(nvim-qt, VS Code, ...) instead of disappearing: `o`, a click on a diff line, Open in the Tasks
panels and the palette open the file there, at the line when the action has one. The buttons say
"Open in editor" in a local folder and "Open in Neovim" with Neovim connected.

Folders open with the system: Explorer on Windows, `open` on macOS, `xdg-open` on Linux; the
editor only when Settings says folders go there. That holds in Repos and in Add and Ignore alike.

A file as of a revision (a deleted line in Pull request, a narrowed commit) has no read-only buffer
without Neovim: it is written as a copy to `<temp>/ops-show/<rev>/<path>` and that copy opens in the
editor. Only what needs a live Neovim stays out: the live cursor in the status bar and a buffer's
text.

No editor set, or one that cannot start: the action shows a message, it does not throw. Notepad is
the fallback on Windows only; on macOS and Linux nothing found says "pick one in Settings".

2026-12-04: the user changed the requirement. The first version hid Open in Neovim, show-at-revision
and the editor keys in local mode; the user asked why the editor picked in Settings (nvim-qt) can't
open the file, and that folders open with the system (`xdg-open` on Linux).

Change: `openspec/changes/purrage-local-git-backend/`.
Coordination: `backlog/docs/doc-76 - purrage integration coordination.md`.

## Acceptance Criteria

- [x] #1 in a local folder every open action starts the editor Settings names with the file and its line
- [x] #2 the open buttons and the palette say "editor" in a local folder, "Neovim" with Neovim
- [x] #3 a file at a revision opens as a copy named after the revision; the repository is untouched
- [x] #4 folders open with the system's opener per platform (Explorer, `open`, `xdg-open`), or the editor when Settings says so, in Repos and in Add and Ignore
- [x] #5 no editor, or one that cannot start, gives a message, not a throw; no Notepad fallback outside Windows
- [x] #6 the status bar shows no dead cursor for a local session; the controls are the same with Neovim
- [x] #7 the launcher is injected: tests start no real process

## Verify

Hands-on checks, kept apart from the build steps.

- [x] Settings, Editor: pick nvim-qt; open a local folder; Changes, click a diff line: nvim-qt opens the file at that line
- [x] (partial: button wiring only; widget test, no real nvim-qt/window) Tasks: a task's Open in editor button (and `o`) opens the file in nvim-qt
  - `o` only, 2026-12-09 in the real window with a stand-in editor command (Ops branch
    `PR-ti4-by-sonnet-task-160`, `verify-local-editor-open`): one start with the task file's absolute
    path and line 1. The button (a mouse click) and a real nvim-qt were not tried, so the box stays open
- [x] Pull request: click a deleted line: a copy of the old file opens, named after the revision
- [x] (partial: folder-row wiring only; widget test, no real Explorer/nvim-qt) Add and Ignore: open a folder row: Explorer shows it (Settings, Folders: editor sends it to nvim-qt)
- [x] Settings, Editor: a command that does not exist; an open action shows "Could not start", nothing crashes
  - verified 2026-12-09 in the real window (Ops branch `PR-ti4-by-sonnet-task-160`,
    `verify-local-editor-missing`, `o` on a task): the notice starts with "Could not start", the
    window stays open in Tasks. The command was pre-seeded, not typed into the Settings field.
    The text carries a raw Dart error with an engine path: TASK-302

Checked 2026-12-09 (Ops `b7d8ab3`): widget tests with a stand-in editor (`editor_wiring_test`, `local_editor_open_test`); no real nvim-qt was started. Open: the Tasks button itself, the folder row in Add and Ignore, and the message as shown on screen.

2026-12-14 partial widget tests (Ops branch `PR-task-160-partial-tests`, each file run twice, `flutter analyze` clean, no real process started):
- `test/tasks_editor_button_test.dart` (partial: button wiring only): clicking the Tasks detail's Open in editor button starts the configured editor command (`nvim-qt -- +{line} {file}` stand-in) with the task file's absolute path and line 1; the tooltip says "Open the file in the editor (o)". A real mouse click on a real window and a real nvim-qt were not tried, so box 2 stays partial.
- `test/add_ignore_folder_open_test.dart` (partial: folder-row wiring only): right-click Open on a folder row sends `C:/repo/src/gen` to the system opener, and to the editor when Settings > Folders is `editor`. Explorer and nvim-qt were fakes, so box 4 stays partial.

## Notes

- 2026-12-22: `verify-local-editor-open` and `verify-local-editor-missing` verified in the real window (Ops `da338b1`), with a
  stand-in editor. A real nvim-qt is still for the user.
