---
id: TASK-232
title: 'ops: fallback archive does not mark Done before the move'
status: To Do
assignee: []
created_date: '2026-11-28'
labels:
  - ops
  - frontend
  - improve-grok47-nov-28
dependencies: []
ordinal: 232000
---

## Description

ops: when the `openspec` command is missing, archive marks the task or proposal Done first, then
merges specs, then moves the folder. A failure after the status write leaves a Done change still
in `openspec/changes/`, with specs half updated. Proposal:
`openspec/changes/ops-archive-without-half-done`.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 a failed spec write or a failed move leaves status, specs and the change folder as they were, and returns an error
- [ ] #2 a successful fallback archive merges the specs, marks Done, and moves the folder
- [ ] #3 the openspec CLI path is unchanged
<!-- AC:END -->
