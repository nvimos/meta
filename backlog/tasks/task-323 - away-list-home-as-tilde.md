---
id: TASK-323
title: 'away list shows the home folder as ~'
status: Needs Test
assignee: []
labels:
  - project:away
  - cli
created_date: '2026-12-13'
dependencies: [TASK-320]
ordinal: 323000
priority: medium
---

Written by: Claude Code, 2026-12-13

## Description

`away list` prints `~/...` for job folders under the home directory (`C:/Users/me/ws/x` becomes
`~/ws/x`). Matching ignores case and only whole folder names. `--json` keeps full paths.

## Change

`openspec/changes/away-list-here/` (section "Home as ~")
