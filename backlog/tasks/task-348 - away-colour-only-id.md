---
id: TASK-348
title: 'away listings: colour only the id'
status: Done
assignee: []
created_date: '2026-12-15'
labels:
  - project:away
dependencies: []
ordinal: 348000
milestone: release26
milestone_id: m-0
priority: medium
---

## Description

In `away info` and every other listing (`away runs`, `away logs -l`, `away list`),
only the id gets the job directory's palette colour. Target and all other
columns are plain. (Project Director, 2026-12-15)

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `away info`, `away runs`, `away logs -l`, `away list` colour only the id
- [ ] #2 Target printed plain; padding stays outside colour codes
- [ ] #3 Palette has no red and no green (they read as failure/success)
- [ ] #4 `away-spec.md` §3 and CLAUDE.md colour rule updated
<!-- AC:END -->
