---
id: TASK-386
title: 'away: record agent token use and cost per run'
status: Needs Test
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
- [x] #1 Decide the source: opencode run output/stats, or the resume target printing a line
- [x] #2 Each agent run log ends with tokens in/out and cost when known
- [x] #3 away runs or info can show the total per job
<!-- AC:END -->

## Notes

- Away `3ce41b7`, 2026-12-22: `go vet` and the whole `go test ./...` pass (26 packages).
- AC #1 is the agent's interpretation, not a decision of the Project Director: the source is a printed
  line `agent usage: in=<tokens> out=<tokens> [cost=<US dollars>]`. Any agent can print it; for
  OpenCode `tool/agentlog` makes it from `opencode run --format json`. away sums the lines into the run
  log's footer and `away info` shows the total per job, from the logs that are kept.
- To try: one real `away-resume wet=1` run, then `away info` (it costs tokens, so it was not run).
