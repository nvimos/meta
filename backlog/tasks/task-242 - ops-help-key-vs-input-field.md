---
id: TASK-242
title: 'ops keys: the question mark opens Help where / focuses an input field'
status: To Do
assignee: []
created_date: '2026-12-01'
labels:
  - ops
  - frontend
  - keyboard
  - bug
dependencies: []
ordinal: 242000
---

## Description

ops: `/` and `?` share a key. In modes where `/` goes to an input field, Shift+slash focuses the
field too instead of opening Help. `?` opens Help in every mode; plain `/` keeps going to the field.

- an empty search or filter field (Repos has one focused on entry) passes `?` on to Help
- a field with text, and message or address fields, type the `?`

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `?` from a list or pane opens Help in every mode, also where `/` focuses a field
- [ ] #2 `?` in an empty search or filter field opens Help; `?` again goes back to that field
- [ ] #3 `/` still focuses the field; the commit message and filled fields type `?`
- [ ] #4 tests cover each mode with a `/` field; `PLAN.md` and the Help key table agree
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] Repos: `?` right after entering the mode opens Help, `?` goes back
- [ ] every mode with a search field: Shift+slash from the list opens Help, `/` focuses the field
- [ ] a commit message accepts `?`
