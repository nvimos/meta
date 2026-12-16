---
id: TASK-382
title: 'away: settle the add-time snapshot tripwire (spec text or code)'
status: To Do
assignee: []
created_date: '2026-12-16'
labels:
  - project:away
milestone: release26
milestone_id: m-0
priority: low
ordinal: 382000
---

## Description

Change: `away-spec-gaps` (openspec/changes/away-spec-gaps, draft).
Spec: `away-spec.md` sec 4.4 and sec 12 item 4; decision D3 (accepted) and D37
(removed the DRY=1 probe the tripwire guarded). Gap found by the 2026-12-16
audit: no tripwire in the add path. Likely a spec-text fix. The Project Director
chooses keep (with a `make -n` check) or drop.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Project Director decision recorded in progress.md (D-number)
- [ ] #2 Spec sec 4.3-4.4 and sec 12 item 4 match the decision
- [ ] #3 No DRY=1 probe text remains in the spec
- [ ] #4 If kept: add writes no files in the folder (test with a temp dir)
<!-- AC:END -->
