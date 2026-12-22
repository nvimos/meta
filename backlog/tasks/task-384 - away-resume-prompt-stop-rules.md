---
id: TASK-384
title: 'away: resume prompt stop rules and fixed report block'
status: To Do
assignee: []
created_date: '2026-12-16'
labels:
  - project:away
milestone: release26
milestone_id: m-0
priority: high
ordinal: 384000
---

## Description

Change: `away-loop-guard` (approved), "Task 384". Source: `away-resume-kinds`
"Findings from the job 3g analysis".
Also replaces away-spec-gaps task 2 (similar output): compare report block
fields, not text. Evidence: `%LOCALAPPDATA%\away\logs\trimmed\report.claude-opus-5-5.md`.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 away-prompt.md requires a final block: done, commits, open, blocked, next (work|blocked|idle)
- [x] #2 Prompt: all open boxes blocked -> next: blocked, no changes, stop
- [x] #3 Prompt: HEAD unchanged since the last report -> no re-verify, no test rerun
- [x] #4 Prompt: ask a question once; never act on your own open question
- [x] #5 Prompt: never commit, merge or remove another session's lane or worktree
- [x] #6 Prompt: the shell is PowerShell; check CLI flags with --help
- [ ] #7 away stalls a job when open, commits=none and next match for 2 runs (Project Director approves warn or stall)
<!-- AC:END -->

## Agent notes, 2026-12-22

- 1 to 6 are in `away-prompt.md` since `3bd27df` and `e1745d3` (2026-12-16), checked by reading
  each rule there on main `ab275aa`. It is prompt text: no test covers it.
- 7 is open: the choice between warn and stall is the Project Director's.
