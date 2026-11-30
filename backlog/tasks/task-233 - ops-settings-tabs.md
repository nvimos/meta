---
id: TASK-233
title: 'ops: settings in tabs, not one long list'
status: To Do
assignee: []
created_date: '2026-11-28'
labels:
  - ops
  - frontend
  - settings
dependencies: []
ordinal: 233000
---

## Description

ops: Settings is one scrolling list of every section. Split it into three tabs (Opening, Files, Window), remember the open tab, and keep every current control and the way each choice saves. No new settings, none removed.

Proposal: `openspec/changes/ops-settings-tabs`

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 a widget test opens Settings, finds the editor on Opening, and does not show the delete rows there
- [ ] #2 switching to Files and back leaves the unsaved editor command in the field
- [ ] #3 a new Settings state over the same prefs opens on the tab that was saved
<!-- AC:END -->
