---
id: TASK-241
title: 'ops Repos: Esc toggles between the repo list and the start screen, with keyboard navigation'
status: Needs Test
assignee: []
created_date: '2026-12-01'
labels:
  - ops
  - frontend
  - repos
  - keyboard
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 241000
priority: low
---

## Description

Part of the OpenSpec change `ops-polish-2026` (milestone release26).

ops: once a repository is open there is no way back to the start screen (recent folders and
addresses, open folder, Connect to Neovim). In the Repos mode Esc toggles between the repo list and
that screen, and the screen works from the keyboard.

- showing the screen keeps the current session connected
- picking a recent entry, opening a folder or connecting replaces the session and lands on the new
  repo list
- a failed connection stays on the screen with the error (the old session is already dropped)
- the existing Esc steps come first: leave the filter, clear the filter text, then toggle
- leaving the Repos mode and coming back shows the list

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Esc on the repo list (empty filter) shows the start screen in the Repos pane, the session
      stays connected
- [x] #2 Esc on the start screen, also from a text field, returns to the repo list with the same
      cursor
- [x] #3 Up / Down (and the other motion keys) move through the Recent rows, Enter opens the one
      under the cursor
- [x] #4 Tab / Shift+Tab visit every stop of the screen and the mode rail; the fields and buttons
      work from the keyboard
- [x] #5 connecting and Start Neovim work from the screen while a session is open
- [x] #6 `PLAN.md`, the Help key table and tests cover the keys
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] open a repo, Repos mode, Esc to the start screen and Esc back: same cursor
- [x] pick a recent folder with the keyboard only
- [x] connect to a Neovim from the screen while a local folder is open
- [x] an address nobody listens on: the error shows, a recent entry reopens the old repo
  - verified 2026-12-09 in the real window, local backend (Ops branch `PR-ti4-by-sonnet-task-241`,
    `verify-start-screen-error`): `127.0.0.1:1` typed, Enter: "no Neovim listening on 127.0.0.1:1"
    on the screen; a Recent entry reopens the repo on main with no error. Not covered: the Connect
    button by mouse, Start Neovim, a Neovim backend as the old session. Not merged yet

Checked 2026-12-09 (Ops `b7d8ab3`): widget tests (`start_screen_test`) with a stand-in session, not the real window. Open: the address nobody listens on, as seen on screen.

## Notes

- 2026-12-04, the user's hands-on round: the repo list keeps its cursor and a recent folder opens
  from the keyboard, but on the start screen (1) Esc away and back lost the Recent cursor, (2) the
  filter above it did not filter, (3) `/` did not focus it. Causes: the screen is built only while
  shown, so its cursor went with it; the filter row was `ExcludeFocus`ed while the screen showed.
  Fix (ops `22d02a9`, branch `PR-repos-start-screen`): the Repos view keeps the Recent cursor; the
  filter takes the keyboard on both screens, narrows Recent on the start screen (no repo is
  picked), `/` there focuses it, Esc / Down / Tab go back to Recent, Enter opens the first match.
  Test: `test/start_screen_test.dart` (TASK-241 test).
- 2026-12-10, two verify cases for the failed address: `verify-connect-error` (on main, reads the
  words on screen through the probe's generic `texts`) and `verify-start-screen-error` (branch
  `PR-ti4-by-sonnet-task-241`, reads probe fields `conn` / `connectError` added for this case
  only). The user asked the agent to pick the one that lasts: `verify-connect-error` stays. It
  checks what the user sees, needs no app code kept for one test, and goes on working when the
  session code changes. The branch is not merged; it stays until the user says to delete it.
