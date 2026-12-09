---
id: TASK-160
title: 'local mode opens files in the chosen editor, folders with the system'
status: Needs Test
assignee:
  - claude
created_date: '2026-11-19'
labels:
  - frontend
  - ops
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
- [ ] Tasks: a task's Open in editor button (and `o`) opens the file in nvim-qt
- [x] Pull request: click a deleted line: a copy of the old file opens, named after the revision
- [ ] Add and Ignore: open a folder row: Explorer shows it (Settings, Folders: editor sends it to nvim-qt)
- [ ] Settings, Editor: a command that does not exist; an open action shows "Could not start", nothing crashes

Checked 2026-12-09 (Ops `b7d8ab3`): widget tests with a stand-in editor (`editor_wiring_test`, `local_editor_open_test`); no real nvim-qt was started. Open: the Tasks button itself, the folder row in Add and Ignore, and the message as shown on screen.
