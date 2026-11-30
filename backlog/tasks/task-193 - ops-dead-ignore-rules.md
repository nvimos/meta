---
id: TASK-193
title: 'Mark dead ignore rules in the Ignore panes'
status: Needs Test
assignee: []
created_date: '2026-11-19'
labels:
  - frontend
  - ops
  - purrage
dependencies:
  - TASK-191
ordinal: 193000
milestone: 2027 Q1
---

## Description

Mark lines of a `.gitignore` that can never have an effect: a negation under a folder an earlier
rule excludes (git does not look inside an excluded folder), a negation with nothing to re-include,
a duplicate line. In memory over the rules the pane already read, no git call; only shapes that can
be decided for certain.

Change: `openspec/changes/ops-dead-ignore-rules/`.

Merged into `main` (2026-11-30, ops `e48098e`); the follow-up fixes are on `PR-ignore-mark-test-wait`.

## Notes

- 2026-11-30: merged into `main` (ops `e48098e`), checked by test; the look in the app is left.
- 2026-11-30: a full test run found the pane's text lagging the dead-line check (a superseded read
  could leave the old text for a while, and `ignorefile_test` read it too early); fixed on
  `PR-ignore-mark-test-wait` (ops `94b1983`): the text goes up first, the marks follow, and the
  tests wait for the pane.
