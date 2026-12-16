---
id: TASK-380
title: 'away: shown_dir and junction/subst resolution for one folder identity'
status: To Do
assignee: []
created_date: '2026-12-16'
labels:
  - project:away
milestone: release26
milestone_id: m-0
priority: medium
ordinal: 380000
---

## Description

Change: `away-spec-gaps` (openspec/changes/away-spec-gaps, draft).
Proposal: `away-list-here`, which says "Built" but is not. Gap found by the
2026-12-16 audit: no `shown_dir` field; `pathutil.Normalize` only cleans text;
`EvalSymlinks` is used only in `internal/sched/sched.go:242`. Short job numbers
are TASK-322 and are not part of this task.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `add` resolves symlinks, junctions and subst drives to the real folder
- [ ] #2 `add` stores the path the user gave as `shown_dir`
- [ ] #3 A junction and a symlink to one folder: one job id, one run lock
- [ ] #4 `away-list-here` status line updated to match the code
<!-- AC:END -->
