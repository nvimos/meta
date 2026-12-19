---
id: TASK-78
title: 'improve f2 git add'
status: To Do
assignee: []
created_date: '2026-11-10'
labels:
  - project:nvim-config
  - todo-2027
  - git-add-improvement
dependencies: []
ordinal: 78000
---

## Description

improve: f2 git add

- detect errors and deal with them
    lua/genja/ext/popup-menu.lua: git add Makefile
    lua/genja/f2/git.lua: warning: in the working copy of 'bootstrap.ps1', LF will be replaced by CRLF the next time Git touches it

From `todo-2027.md`, section "git add improvement".

## Notes

- 2026-12-19 run `20261219T150644Z`, lane `tests-f2`: TASK-78 is a
  todo-2027 improvement not built in this run; its boxes stay open. See
  TASK-402 notes.

## Original notes

```markdown
- [ ] improve: f2 git add
  - detect errors and deal with them
      lua/genja/ext/popup-menu.lua: git add Makefile
      lua/genja/f2/git.lua: warning: in the working copy of 'bootstrap.ps1', LF will be replaced by CRLF the next time Git touches it
```
