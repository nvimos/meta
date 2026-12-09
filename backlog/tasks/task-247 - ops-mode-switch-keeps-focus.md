---
id: TASK-247
title: 'ops: a mode switch gives the keys to the mode, where they were when it was left'
status: Needs Test
assignee: []
created_date: '2026-12-02'
labels:
  - ops
  - frontend
  - keys
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 247000
priority: low
---

## Description

ops: today Alt+[ / Alt+] (and Alt+1..9) switch the mode and put the keyboard on the mode rail
(commit `6c62a75` in nvimos-ops, "Alt switches leave the rail focused"). Up / Down then walk the rail,
not the mode. I switch modes with Alt+[ / Alt+], and the next plain key should already act inside
the mode that is shown.

Follows TASK-181 (final mode rail and keys), where the rail and its keys were settled, and the
OpenSpec change `ops-back-at-start` (Alt steps are not back places; unchanged here).

Part of the OpenSpec change `ops-polish-2026` (milestone release26).

What I want:

- after a mode switch the keyboard is in the mode, not on the rail: the pane right of the rail (the
  mode's first list or pane) on the first visit
- each mode remembers where the keyboard was when I left it: the pane or field and the item in it.
  Example: in Add and Ignore on the third row, Alt+] to History, move around there, Alt+[ back: the
  keyboard is on the third row of Add and Ignore again (or whatever row I left)
- the same for every mode and every way of switching (Alt+[ / Alt+], Alt+1..9, a rail click, the
  wheel over the rail: the user confirmed the wheel and Alt+N behave as Alt+[ / Alt+], 2026-12-02); the rail is still one Tab stop and Left from a leftmost list still reaches it
- a remembered element that is gone (the row's file was committed, a field that is hidden now): the
  mode's own fallback, the nearest item in that list, else its first pane
- the `?` / Help return already remembers "the mode and the element that had the keyboard"
  (`_beforeHelp` in `lib/ui/shell.dart`); one mechanism should serve both

PLAN.md (the mode rail, Keys) and Help describe the new behavior in the same commit as the code.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Alt+[ / Alt+] and Alt+1..9 leave the keyboard in the shown mode, not on the rail
- [x] #2 the first visit to a mode focuses its first pane right of the rail
- [x] #3 coming back to a mode puts the keyboard on the pane and item it had when the mode was left, in every mode
- [ ] #4 a remembered item that is gone falls back to the nearest item, else the mode's first pane
- [x] #5 the rail stays reachable (Tab, Left from a leftmost list) and Help's `?` return keeps working
- [x] #6 a widget test switches away and back in each mode and checks the focused element and item
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] Alt+] from Changes to Add and Ignore, then `j`: the list moves, not the rail
- [x] Add and Ignore on the third row, Alt+] to History, move there, Alt+[ back: the third row has the keyboard
- [x] Changes with the keyboard in the diff, switch away and back: the diff has it again
- [x] a rail click into a mode, then `j`: it moves in the mode

Checked 2026-12-09 (Ops `b7d8ab3`): widget test of the shell (`mode_focus_test`), not the real window.

## Notes

- 2026-12-04, test round, three findings (nvimos-ops `fb794ae`, tests in `test/mode_focus_test.dart`)
  - Crawler to Tasks lost the keys: did not reproduce on main `48388a6` (Repos, Log, the Repos start
    screen, a pick that reconnects to another repo; rail click, Alt+N, Alt+[ / Alt+]); a test pins
    Repos and Log to Tasks, then `j`. If it shows again, note what was on screen before the switch
  - Settings ignored `j` and took `?` as its search (it matched the slash key, not the character):
    `?` opens Help, `/` the search, `j` / `k` and the arrows scroll the page, Page Up / Down a view
    less one line
  - Help's Left / Right went to a key out of view, or out of the grid (Flutter's directional focus):
    the grid now moves by its own neighbours and scrolls the key into view; an arrow from the mode
    itself takes the first key in view
