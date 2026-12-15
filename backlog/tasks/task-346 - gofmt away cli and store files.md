---
id: TASK-346
title: "gofmt away cli and store files"
status: To Do
assignee: []
labels:
  - project:away
  - go
  - housekeeping
created_date: '2026-12-15'
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 346000
priority: low
---

Written by: PM session (OpenCode), 2026-12-15

## Description

`gofmt -l internal cmd tool` on main flags three away files left unformatted:

- `internal/cli/add_test.go`
- `internal/store/store.go`
- `internal/store/store_slow_test.go`

Run `gofmt` on them, check the diff is formatting only, and verify `gofmt -l`
is clean plus `go vet ./...` and the fast and slow test suites pass.
