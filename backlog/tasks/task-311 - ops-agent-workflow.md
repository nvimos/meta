---
id: TASK-311
title: 'agent workflow: hooks, per-branch results, text guard, budget, trimmed CLAUDE.md'
status: In Progress
assignee: []
labels:
  - project:ops
  - workflow
  - agents
created_date: '2026-12-10'
dependencies: []
ordinal: 311000
priority: medium
---

## Description

Turn the written rules that trip the work up into mechanisms, from the workflow review of 2026-12-10.
Proposal: `openspec/changes/ops-agent-workflow`.

## Steps

- [x] 2. verify results per branch or agent: `results/verify/<tag>/` (Ops, 2026-12-10)
- [x] 2b. no shared case table: each case has a `label`; `list_cases.ps1` prints the table (Ops, 2026-12-10)
- [ ] 3. size and mojibake guard in CI and pre-commit
- [ ] 1. PreToolUse hook for the "never" rules
- [ ] 4. budget read between rounds; a hook past the limit
- [ ] 6. CLAUDE.md trimmed, histories and build notes moved
- [ ] 7. prepare-commit-msg hook for the task and proposal lines
- [ ] 5. own-session desktop (`ops-interactive-own-session`)
- [ ] 9. try `dart mcp-server`; then a read-only MCP in Ops

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] a verify run on a `PR-` branch writes into `results/verify/<branch without PR->/`, and merging two
      such branches gives no conflict in `results/`
