---
id: TASK-369
title: 'away help: usage forms stacked, flags in columns'
status: To Do
assignee: []
created_date: '2026-12-15'
labels:
  - project:away
ordinal: 369000
milestone: release26
milestone_id: m-0
priority: medium
---

## Description

openspec change `away-stacked-help` (addition). Usage lines with several
forms are one long line joined by ` | `. Stack them instead, for every
command, in the usage error and in `<cmd> --help`:

```
usage: away logs <id>          [-N] [-v] [-r]
       away logs .             [-N] [-v] [-r]
       away logs -l [<id>|.]        [-v] [-r]
       away logs --prune --keep N
```

- One form per line; `away <cmd>` aligned under the first.
- Order forms by likeness (single id / `.`, list form, maintenance last).
- Each shared flag has its own column; a missing flag leaves a gap.
- Forms sharing no flags (`--prune --keep N`) are not aligned.
- Lay out by computing columns, not hand-padded strings.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 No usage line in `away` contains ` | ` between forms
- [ ] #2 Every multi-form command uses the stacked layout
- [ ] #3 Tests check every form is present, not column positions
- [ ] #4 `help-layout.md` documents the rule
<!-- AC:END -->
