---
id: TASK-89
title: 'move or document alma vimrc'
status: Needs Test
assignee: []
created_date: '2026-11-08'
labels:
  - project:nvim-config
  - c-users-jazzo
  - cleanup-release-2026
dependencies: []
ordinal: 89000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

move or document `lua/genja/vimrc.almalinux.vim`

- CLAUDE.md "Alma vimrc split" says what it is; the README doesn't

From `legacy/todo-cleanup-release-2026.md`, section "cleanup release 2026".

## Progress

- 2026-12-06: documented, not moved. The root `readme.md` Layout now says what `lua/genja/vimrc.almalinux.vim` is (the plain
  Vim 9 fallback `init.vim` sources; Neovim takes only its portable top half) (nvim branch `PR-release26-cleanup`, commit 21e74b8).

**Decision (review):** 2026-12-06: the file stays in `lua/genja/`: `init.vim`, `after/plugin/genja-autoresource.lua` and
two Lua files refer to that path, and CLAUDE.md "Alma vimrc split" already describes the rules. Moving it would change
four references for no gain.

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] the Layout paragraph in `readme.md` reads right to you

## Original notes

```markdown
- [ ] move or document `lua/genja/vimrc.almalinux.vim` (2026-11-08)
  - CLAUDE.md "Alma vimrc split" says what it is; the README doesn't
```
