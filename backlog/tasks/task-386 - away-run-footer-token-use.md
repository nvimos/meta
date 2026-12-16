---
id: TASK-386
title: 'away: record agent token use and cost per run'
status: To Do
assignee: []
created_date: '2026-12-16'
labels:
  - project:away
milestone: release26
milestone_id: m-0
priority: low
ordinal: 386000
---

## Description

Change: `away-loop-guard` (approved), "Task 386". Job 3g ran 573 agent runs;
their token use and cost are unknown because nothing records them. The resume
target (or away) should record them so a loop's cost can be measured and a
token budget per job (an open item of the proposal) can be enforced.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Decide the source: opencode run output/stats, or the resume target printing a line
- [ ] #2 Each agent run log ends with tokens in/out and cost when known
- [ ] #3 away runs or info can show the total per job
<!-- AC:END -->
