---
id: TASK-243
title: 'ops Pull request: a toggle that adds tags to the base and head pickers'
status: Needs Test
assignee: []
created_date: '2026-12-01'
labels:
  - ops
  - frontend
  - pull-request
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 243000
priority: low
---

## Description

Part of the OpenSpec change `ops-polish-2026` (milestone release26).

ops: the base and head pickers of the Pull request mode list branches only. A toggle button on the
view bar, after Unified, Split and Merge, adds the repository's tags to both drop-downs.

- off by default
- only tags are added, no other refs
- tags follow the branches, newest first, and are marked as tags
- the default base and head stay branches
- switching it off keeps a picked tag; it only leaves the lists

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 the Pull request view bar has a Tags toggle, off by default; Changes and History have none
- [x] #2 with it on, both pickers list the tags after the branches, filter them and pick them
- [x] #3 with it off, the pickers list branches only
- [x] #4 both backends list tags; a relay without the call gives none
- [x] #5 `PLAN.md` and tests cover the toggle
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] toggle on, pick a tag as base: commits and diff since the tag show
- [ ] toggle off: the tags leave both lists, the picked tag stays
- [ ] the same over a connected Neovim
