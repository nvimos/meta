---
id: TASK-88
title: 'collapse lazyp unused folders'
status: Needs Test
assignee: []
created_date: '2026-11-08'
labels:
  - project:nvim-config
  - c-users-jazzo
  - cleanup-release-2026
dependencies: []
ordinal: 88000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

collapse the `lua/lazyp/unused-*` folders

- specs marked `-- not used: 2026-10` keep their comment; decide which folder they live in

From `legacy/todo-cleanup-release-2026.md`, section "cleanup release 2026".

## Progress

- 2026-12-06: the five folders `lua/lazyp/unused-{archived,deprecated,example-specs,failed,lib}` moved into
  `lua/lazyp/unused/` (nvim branch `PR-release26-cleanup`, commit a2c4e8d); paths in `map-plugin/llm.lua`, the llm
  spec and `readme.cheatsheet.md` follow. Nothing imported any of them (`lazy-plug-spec.lua` imports named folders).

**Decision (review):** 2026-12-06: the specs marked `-- not used: 2026-10` that sit in live folders (fugitive, nvim-cmp,
smart-splits, mini-starter, neovim-gui-shim) stay where they are with their comment: some are partly active
(`enabled = false` blocks, notes), so moving them could change what loads. Only whole `unused-*` folders were merged.

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] nvim starts; `:Lazy` shows no new plugin and no missing spec

## Original notes

```markdown
- [ ] collapse the `lua/lazyp/unused-*` folders (2026-11-08)
  - specs marked `-- not used: 2026-10` keep their comment; decide which folder they live in
```
