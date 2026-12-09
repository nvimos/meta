---
id: TASK-242
title: 'ops keys: the question mark opens Help where / focuses an input field'
status: Done
assignee: []
created_date: '2026-12-01'
labels:
  - ops
  - frontend
  - keyboard
  - bug
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 242000
priority: low
---

## Description

Part of the OpenSpec change `ops-polish-2026` (milestone release26).

ops: `/` and `?` share a key. In modes where `/` goes to an input field, Shift+slash focuses the
field too instead of opening Help. `?` opens Help in every mode; plain `/` keeps going to the field.

- an empty search or filter field (Repos has one focused on entry) passes `?` on to Help
- a field with text, and message or address fields, type the `?`

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 `?` from a list or pane opens Help in every mode, also where `/` focuses a field
- [x] #2 `?` in an empty search or filter field opens Help; `?` again goes back to that field
- [x] #3 `/` still focuses the field; the commit message and filled fields type `?`
- [x] #4 tests cover each mode with a `/` field; `PLAN.md` and the Help key table agree
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] Repos: `?` right after entering the mode opens Help, `?` goes back
  - verified 2026-12-09 by a verify run with real keys, local backend, Ops `0a91b03`
    (`verify-help-keys`, `results/verify/result-0a91b03-dirty.json`; the checkout was clean, the
    `-dirty` was the runner's fault, fixed in `f7b3fc1`)
- [x] every mode with a search field: Shift+slash from the list opens Help, `/` focuses the field
  - History, Add and Ignore, Tasks and Settings: the same run, real keys
  - Repos from its list: `test/help_key_test.dart` only
- [x] a commit message accepts `?`
  - verified 2026-12-09 by a verify run with real keys, local backend, Ops `2464a78`
    (`results/verify/result-2464a78.json`); kept as a lasting check
