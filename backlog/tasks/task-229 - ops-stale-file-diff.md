---
id: TASK-229
title: 'ops: a refresh must not paint the previous file''s diff'
status: To Do
assignee: []
created_date: '2026-11-28'
labels:
  - ops
  - frontend
  - improve-grok47-nov-28
dependencies: []
ordinal: 229000
---

## Description

ops: in the Changes mode, a refresh can finish after I have clicked another file and store the old
file's diff under the new selection. `select` does not bump the generation counter that the
refresh checks. Proposal: `openspec/changes/ops-stale-file-diff`.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 a diff that returns after the selection has moved is not stored
- [ ] #2 a diff that returns for the file still selected is stored
- [ ] #3 a newer refresh still wins over an older one
<!-- AC:END -->
