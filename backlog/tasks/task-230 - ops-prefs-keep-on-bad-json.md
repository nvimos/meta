---
id: TASK-230
title: 'ops: a bad state.json is kept aside, not overwritten'
status: To Do
assignee: []
created_date: '2026-11-28'
labels:
  - ops
  - frontend
  - improve-grok47-nov-28
dependencies: []
ordinal: 230000
---

## Description

ops: if `%APPDATA%/nvimos/state.json` cannot be decoded, load pretends the settings are empty but
still points at the real file. The next save writes that empty map and drops last-seen times,
branch links, recents and rail order. Proposal: `openspec/changes/ops-prefs-keep-on-bad-json`.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 a truncated or non-object state.json is renamed aside on load and is not overwritten by the next save
- [ ] #2 a notice names the aside path
- [ ] #3 a missing file still starts empty and is created on save, with no aside copy
<!-- AC:END -->
