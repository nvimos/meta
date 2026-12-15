---
id: TASK-356
title: 'away add: status-line scan misses lines held in make variables'
status: To Do
assignee: []
created_date: '2026-12-15'
labels:
  - project:away
dependencies: []
ordinal: 356000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

`makefile.ShowsStatusLine` scans recipe text from `make -pqRr` (824e89d),
which prints recipes unexpanded (`@echo $(MSG)`). A "remaining work" line held
in a variable is missed, so `away add` gives a false "no status line" warning;
the job is still added. Found in review.tick-skip.haiku.md.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Variables referenced in recipes are expanded from the `make -p` variable database before the scan
- [ ] #2 Test: status line via a variable gives no warning
- [ ] #3 Still never runs any recipe (the `+touch marker` test stays green)
<!-- AC:END -->
