---
id: TASK-351
title: 'away targets: list compatible make targets as its own command'
status: To Do
assignee: []
created_date: '2026-12-15'
labels:
  - project:away
dependencies: []
ordinal: 351000
milestone: release26
milestone_id: m-0
priority: medium
---

## Description

The mode that showed compatible targets to add (formerly part of bare `away`)
becomes a separate command, `away targets`. It reads the Makefile in the
current folder and prints the targets that `away add` would accept. Targets
from included makefiles (`include`, `-include`, `sinclude`) count too.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `away targets` prints the compatible targets of `./Makefile`
- [ ] #2 Targets defined in included makefiles are listed
- [ ] #3 No Makefile in the folder is an error with nonzero exit
- [ ] #4 The old mode no longer lists targets (or points to `away targets`)
- [ ] #5 `away-spec.md` §3 and all help levels updated
<!-- AC:END -->
