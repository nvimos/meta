---
id: TASK-309
title: 'ops merge view: three panes, take both, auto-resolve in tiers'
status: To Do
assignee: []
labels:
  - project:ops
  - merge
created_date: '2026-12-10'
dependencies: []
ordinal: 309000
priority: medium
---

## Description

The Merge view only picks ours or theirs per hunk and does not look like Meld. Replace it with
three panes (ours | result | theirs) in the app's look, take both as a first-class choice, and
auto-resolve in tiers (safe, structural, assisted), every suggestion checked before it counts.

The user, 2026-12-10: most conflicts are two lines of development; keep both, look like Ops, not
like old Meld; research how others auto-resolve.

Proposal: `openspec/changes/ops-merge-view` (research, tiers, open questions).
