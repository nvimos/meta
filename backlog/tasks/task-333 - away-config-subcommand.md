---
id: TASK-333
title: 'away: config sub-command dumps defaults and sets tool locations'
status: To Do
assignee: []
labels:
  - project:away
  - go
  - cli
created_date: '2026-12-13'
dependencies: [TASK-332]
ordinal: 333000
priority: medium
---

Written by: Muse Ember 1.1 Free (OpenCode), 2026-12-13

## Description

Implement the `away config` sub-command from
`openspec/changes/away-config/proposal.md`: one config file
(`<state dir>\config.json`, `schema_version` 1) holding per-tool search
lists (`sh`, `make`, `pwsh`, `cmd`), seeded from the built-in known
locations (TASK-332) the first time it is needed.

- `away config` — write the default file if none exists, then print the
  effective config JSON. Corrupt/wrong-schema file: loud error, exit 1,
  never silently reset.
- `away config get <key>` / `away config set <key> <value>` (and the
  proposal's append form for lists); unknown keys exit 2.
- Resolution consumes the file per the proposal's order: config list →
  PATH → built-ins. A corrupt config must not break unrelated commands:
  resolver falls back to PATH + built-ins and logs `config_unusable`
  (proposal flags this for review).

Per the proposal-review rule, get a fresh-context review of the proposal
first (muse-ember; flint verifies the implementation afterwards), fold
agreed points in, mark disagreements OPEN-DISAGREEMENT with both
positions, then implement the agreed parts.

## Verify

- [ ] On a fresh temp state dir, `away config` writes `config.json` with
      the built-in lists and prints the same JSON; second run prints
      without rewriting.
- [ ] `set` a `tools.sh` path, then a scheduled-context run (registry
      PATH without `sh`) finds `sh` from the config list.
- [ ] Corrupt config: `away config` exits 1 with a clear message;
      `away list` still works and logs `config_unusable`.
- [ ] Spec section 3 + section 10 config bullet, stacked help and
      completion tables updated in the same commit; cli/toolpaths tests
      pin get/set/append, unknown-key exit 2, precedence order.

## Change

`openspec/changes/away-config/proposal.md`
