---
id: TASK-423
title: 'ops ui: every element the debug bar can name has a descriptive label'
status: To Do
assignee: []
created_date: '2026-12-21'
labels:
  - project:ops
  - ui
dependencies: []
ordinal: 423000
priority: medium
---

## Description

Change: `ops-polish-2026`. The debug bar (`lib/ui/debug_bar.dart`) names the focused element by
its role, from `FocusNode.debugLabel` and the `focusRoles` tables. The commit element of Pull
request (the row beside the commit button) shows with no name: a click there says the item is not
labeled. Give it a descriptive one (e.g. "commit messages"), then audit the rest: every
`FocusNode` without a `debugLabel`, every widget-level role missing from `focusRoles`. The audit
goes in the notes as a list.

The general rule goes into CLAUDE.md (UI code): adding or changing a UI element includes checking
that the debug bar can name it descriptively.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 the commit element of Pull request is named descriptively in the debug bar
- [ ] #2 an audit list of other unnamed focusables is in the notes; each is labeled or has one line why not
- [ ] #3 CLAUDE.md carries the rule
- [ ] #4 analyze clean
