---
id: TASK-307
title: 'ops plan: file names say what they own (ui-, input-, look-, data-, code-, check-, meta-)'
status: To Do
assignee: []
labels:
  - project:ops
  - docs
created_date: '2026-12-10'
dependencies: []
ordinal: 307000
priority: low
---

## Description

Rename and split the files of `plan-md/` so each name says what it owns: a prefix for the kind of
thing (`ui-`, `ui-shared-`, `input-`, `look-`, `data-`, `code-`, `check-`, `meta-`), then the mode,
sub view and element. No rail numbers in the names. The text of files that hold several sub views
moves into their own files, and every reference to a plan file is updated in the same change.

The user, 2026-12-10: the prefixes are fine; do it later, after the pending merges, since the
`PR-*` branches edit `plan-md/` too.

Proposal: `openspec/changes/ops-plan-file-names` (the file table, the references, the checks).

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] the user reads the new file list and finds a rule by its name
