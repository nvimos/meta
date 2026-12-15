---
id: TASK-336
title: "away config help and --list; tidy help layout"
status: Done
assignee: []
labels:
  - project:away
  - go
  - cli
created_date: '2026-12-14'
dependencies: []
ordinal: 336000
priority: medium
---

Written by: PM session (OpenCode), 2026-12-14

## Description

`away config` help was unclear: no list flag, keys not listed in one place, examples
crammed at the top. The main `-hhh` help also had ragged columns.

Deliver:

- `away config --list` / `-l`: list all accepted keys and their effective values.
- `away config --help` follows `help-layout.md`: commands column + description, flags
  indented about 4 columns right of the first argument, key list with defaults and
  accepted values, clear list/get/set guidance.
- Main `-hhh` and relevant per-command help follow `help-layout.md`; every defined
  command and every current flag appears in help output.
- Layout principle documented in `help-layout.md`; presence tests only (no layout
  snapshot tests).
- Spec §3 config paragraph, usage/help/completion updated in the same commit.

Lane `PR-config-help`, worktree `../nvimos-away-team.ws/config-help`.
