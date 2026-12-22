---
id: TASK-300
title: 'ops: the modifier-key rule in one place, so no view can miss it'
status: Needs Test
assignee: []
created_date: '2026-12-09'
labels:
  - project:ops
  - keys
  - hardening
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 300000
priority: medium
---

## Description

Ctrl, Alt or Meta with a letter must not run that letter's plain command: Alt+X is not `x`, even
though Windows still reports the letter in the key event. Alt with Control is AltGr, which types
`[ ] { }` on many layouts, so it counts as typing.

The rule lives in `commandChar(KeyEvent)` (`lib/ui/nav_keys.dart`), and each view has to remember
to call it before it hands a key to its `KeySequence`. Five do (Add and Ignore, Repos, History,
Tasks, the ignore dialog). Others read `e.character` directly, and `KeySequence.press(String?)`
takes whatever it is given: Changes passes `e.character` straight to its `KeySequence`, and so do
the shell's rail keys and Pull request's keys. A new view can forget the rule the same way. This
was found in the merge review of 2026-12-08 (`PR-focus-regressions`, `PR-alt-letters`).

The change: one entry point applies the rule. `KeySequence` takes the `KeyEvent` (or a `press`
that reads `commandChar` itself), so a view cannot hand it a raw character. The places that compare
`e.character` with a fixed key (`/`, `?`, `C`, `P`, space) go through the same rule or say why
not. A scan test then fails on any direct `.character` read in `lib/ui` outside the entry point and
a short, commented allowlist.

## Acceptance

- [x] the rule (Alt or Meta without Control: no command character; AltGr counts as typing) is
      applied in one place, and every `KeySequence` gets its keys through it
- [x] Changes, the rail and Pull request ignore Alt+<letter> and Meta+<letter> as the other views do
- [x] tests per mode with keys: Alt+letter, Meta+letter and Ctrl+Alt (AltGr) letter, and the plain
      letter still works
- [x] a scan test fails on a new direct `.character` read in `lib/ui` outside the entry point and
      its allowlist
- [x] `make analyze` clean, the key tests and `key_drift_test` pass

## Agent notes

Direct `.character` reads in `lib/ui` on main `2464a78` (2026-12-09), 12 files besides the
definition in `nav_keys.dart` and `key_sequence.dart`:

- `add_ignore_view.dart:701` (`/`), `connect.dart:221` (`/`), `dirs_view.dart:238` (`/`) and
  `:257`, `settings_view.dart:112` (`/`), `tasks/tasks_view.dart:519` (`/`)
- `changes_view.dart:360`: `_keys.press(e.character)`, no `commandChar`
- `shell_keys.dart:46-54` (`?`, `C`, `P`, `/`, Help typing, `_railKeys.press(e.character)`) and
  `:215` (`_prKeys.press(e.character)`)
- `shell_modes.dart:94` (space), `branch_picker.dart:402`, `debug_bar.dart:338` (shows the key,
  likely allowlisted)

`commandChar` callers: `add_ignore_view.dart` (556, 572, 593, 641), `dirs_view.dart:256`,
`history_view.dart` (243, 260), `ignore_dialog.dart:84`, `tasks/tasks_view.dart:542`.
`KeySequence.pressLogical` (`key_sequence.dart:34`) is the fallback when `character` is null.

## Agent notes, 2026-12-22

- Merged in Ops as `8e18367` (`147769b`); this file was not updated then.
- Proof: `make test` on main `d4b83bc` passed (1,012 tests), with `modifier_keys_test`,
  `key_sequence_test`, `character_read_scan_test` and `key_drift_test`; `make analyze` clean.
