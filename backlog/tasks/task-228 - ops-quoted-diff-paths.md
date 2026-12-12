---
id: TASK-228
title: 'ops: quoted git paths in diffs and hunk patches'
status: Done
assignee: []
created_date: '2026-11-28'
labels:
  - project:ops
  - project:backend
  - improve-grok47-nov-28
dependencies: []
ordinal: 228000
---

## Description

ops: a diff of a file whose name git quotes (a space, or a non-ASCII byte, under the default
`core.quotePath`) is parsed as an empty path, and a hunk patch for that file is written unquoted,
so `git apply` refuses it. Staging, unstaging, discarding or opening a line then hits the wrong
file. Proposal: `openspec/changes/ops-quoted-diff-paths`.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 a quoted diff header with a space or an octal escape parses to the real path, in the local parser and the relay parser
- [x] #2 an unquoted header still parses as it does today
- [x] #3 a hunk patch for a path that needs quoting is quoted, and `git apply` accepts it in a temp repo
- [x] #4 a hunk patch for a plain path stays unquoted
<!-- AC:END -->
