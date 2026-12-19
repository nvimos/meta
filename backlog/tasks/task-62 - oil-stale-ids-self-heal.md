---
id: TASK-62
title: 'oil stale ids self-heal'
status: To Do
assignee: []
created_date: '2026-11-07'
labels:
  - project:nvim-config
  - todo-2027
  - new-setup-2027
dependencies: []
ordinal: 62000
---

## Description

oil: self-heal stale entry ids after `:Lazy reload oil.nvim`

- reload empties oil's module-local cache (oil/cache.lua); open oil buffers keep the old ids,
  so preview and select fail with `Entry N missing parent url`
- call sites: `toggle_preview_fit` (lua/genja/oil/plug/preview.lua), `select_custom` (lua/genja/oil/open.lua)
- fix: one helper in lua/genja/oil/utils: pcall the oil call; on `missing parent url` run `:e!` on the oil buffer,
  put the cursor back on the same entry name, retry once; notify via SRC only if the retry fails
- workaround until then: `:e!` in each oil buffer, or restart nvim

From `todo-2027.md`, section "new setup 2027".

## Original notes

```markdown
- [ ] oil: self-heal stale entry ids after `:Lazy reload oil.nvim` (2026-11-07)
  - reload empties oil's module-local cache (oil/cache.lua); open oil buffers keep the old ids,
    so preview and select fail with `Entry N missing parent url`
  - call sites: `toggle_preview_fit` (lua/genja/oil/plug/preview.lua), `select_custom` (lua/genja/oil/open.lua)
  - fix: one helper in lua/genja/oil/utils: pcall the oil call; on `missing parent url` run `:e!` on the oil buffer,
    put the cursor back on the same entry name, retry once; notify via SRC only if the retry fails
  - workaround until then: `:e!` in each oil buffer, or restart nvim
```

## Notes

- 2026-12-19 run `20261219T140136Z` (TASK-400): self-heal helper in
  `lua/genja/oil/utils.lua` is not implemented yet. No test added; box stays
  open with that reason.
