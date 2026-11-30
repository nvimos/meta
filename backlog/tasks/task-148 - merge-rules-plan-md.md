---
id: TASK-148
title: 'merge rules in plan.md'
status: Done
assignee: []
created_date: '2026-11-14'
labels:
  - frontend
  - ops
dependencies:
  - TASK-147
ordinal: 148000
---

## Description

Rewrite the merge rules in Ops's `PLAN.md` to match merging beside the checkout: when the folder-less
path is used, the overlap choices, the unsaved-buffer refusal, the merge worktree and its path.

Change: `openspec/changes/merge-beside-checkout/`.

## Acceptance Criteria

- [x] #1 PLAN.md states the merge rules as built

## Notes

- 2026-11-30: merged (`PR-ui-debt`, `4f9d453`).
