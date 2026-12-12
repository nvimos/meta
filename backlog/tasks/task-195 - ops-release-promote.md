---
id: TASK-195
title: 'ops release promote: prerelease first, promote a tested build'
status: Needs Test
assignee: []
created_date: '2026-11-19'
labels:
  - project:ops
  - ci
dependencies: []
ordinal: 195000
---

## Description

ops: release builds (weekly CI, `make release`) publish as prereleases; a manual promote workflow makes a tested one the Latest release, without building again.

Change: `openspec/changes/ops-release-promote/`

## Acceptance Criteria

- [x] #1 CI and `make release` publish prereleases
- [x] #2 a promote workflow (and `make promote tag=`) marks a prerelease Latest
- [x] #3 promote refuses a tag that is not a prerelease
