---
id: TASK-310
title: 'ops merge view: conflicts made on purpose, tried in Ops, Meld and Mergiraf, fixed in rounds'
status: To Do
assignee: []
labels:
  - project:ops
  - merge
  - verify
created_date: '2026-12-10'
dependencies:
  - TASK-309
ordinal: 310000
priority: medium
---

## Description

Build throwaway repositories with conflicts of every kind, merge them in Ops' merge view, run the
same conflicts through Meld and Mergiraf, and turn what is wrong into tasks; fix, rerun, until a
round finds nothing new. Each fix leaves a lasting check.

The user, 2026-12-10: a proposal for now, set off later (probably not today).

Proposal: `openspec/changes/ops-merge-view-trials`.
