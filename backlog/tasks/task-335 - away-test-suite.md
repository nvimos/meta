---
id: TASK-335
title: 'away team: improve test suite (measure, split, clean up)'
status: Done
assignee: []
created_date: '2026-12-14'
milestone: away core stable
milestone_id: m-5
labels:
  - project:away
  - go
  - windows
  - testing
dependencies: []
ordinal: 335000
priority: medium
---

## Description

Improve the away test suite: keep `go test ./... -timeout 15s` green and fast,
split slow/edge cases behind `//go:build slow`, clean up temp artifacts, add
parallelism and coverage work.

Proposal: `openspec/changes/away-test-suite/`.
Spec: `nvimos-away-team/away-spec.md`.
CLAUDE.md Testing discipline holds the rules.

## Change

`openspec/changes/away-test-suite/`

## Verify

- `go test ./... -timeout 15s` green
- `make test` (fast) and `make test-slow` exist
- temp-folder count unchanged before/after a run