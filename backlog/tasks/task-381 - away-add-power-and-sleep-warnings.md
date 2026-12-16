---
id: TASK-381
title: 'away: power and sleep warnings at add'
status: To Do
assignee: []
created_date: '2026-12-16'
labels:
  - project:away
milestone: release26
milestone_id: m-0
priority: medium
ordinal: 381000
---

## Description

Change: `away-spec-gaps` (openspec/changes/away-spec-gaps, draft).
Spec: `away-spec.md` sec 4.3 step 4 and sec 7.2. Gap found by the 2026-12-16
audit: `internal/cli/add.go` has no power or sleep check; `internal/cli/list.go:623-624`
still prints "battery: TODO" and "sleep: TODO".

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `add` warns on stderr when sleep is enabled on AC or DC
- [ ] #2 `add` warns when the power source is battery
- [ ] #3 A warning never rejects the add
- [ ] #4 Test with a fake power seam: warning text and exit code 0
<!-- AC:END -->
