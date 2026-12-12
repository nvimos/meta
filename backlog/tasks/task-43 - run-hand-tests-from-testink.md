---
id: TASK-43
title: 'run hand tests from testink'
status: To Do
assignee: []
created_date: '2026-11-10'
labels:
  - project:nvim-config
  - todo-2026-neovim011
  - release-v2026
dependencies: []
ordinal: 43000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

3. hand tests: `backlog/docs/doc-9 - testink-now.md` and the untested items in todo-ideas.md (all,...

From `todo-2026-neovim011.md`, section "release v2026".

- Untested lists of the auto-todo runs:
  - `backlog/docs/doc-69 - untested-2026-10-23.md`: Untested features, 2026-10-23
  - `backlog/docs/doc-70 - untested-2026-10-24.md`: Untested features, 2026-10-24
  - `backlog/docs/doc-71 - untested-2026-10-26.md`: Untested features, 2026-10-26
  - `backlog/docs/doc-72 - untested-2026-10-29.md`: Untested, 2026-10-29
  - `backlog/docs/doc-73 - untested-2026-10-31.md`: Untested features, 2026-10-31 (auto-todo-20261031-0527)
  - `backlog/docs/doc-74 - untested-2026-11-05.md`: Untested features, 2026-11-05 (auto-todo-20261105-2109)
  - `backlog/docs/doc-75 - untested-2026-11-10.md`: Untested, 2026-11-10 (auto-todo-20261110-0032)

## Progress

- 2026-12-06: not done, it is hands-on by definition. State of the lists: `doc-9 - testink-now.md` has 2 open items; the
  untested lists hold open items (doc-69: 30, doc-70: 3, doc-71: 5, doc-72: 6, doc-73: 5, doc-74: 32, doc-75: 9; `- [ ]`
  lines, counted by grep).

**Decision (review):** 2026-12-06: the task says "all, or a must-pass subset: open". Proposal: the must-pass subset is
doc-9 plus doc-75 and doc-74 (the newest, 43 items); the older lists are mostly features since superseded. Your call.

## Original notes

```markdown
- [ ] 3. hand tests: todo-test/testink-now.md and the untested items in todo-ideas.md (all, or a must-pass subset: open)
```
