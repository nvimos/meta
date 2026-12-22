---
id: TASK-303
title: 'ops interactive: the key sender has no arrow tokens'
status: Needs Test
assignee: []
created_date: '2026-12-09'
labels:
  - project:ops
  - testing
  - verification
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 303000
priority: low
---

## Description

`tool/interactive/ahk/keys.ahk` knows `down`, `up`, `enter`, `escape`, `tab`, `space` and letters, but
not `left` or `right`. A case that wanted Right failed with `ahk keys failed (exit 2): ... unknown
token: right` (TASK-160, `verify-local-editor-open`, 2026-12-09) and used `l` instead, which is the
same key in Ops but hides what the case means.

Add `left`, `right`, `home`, `end`, `pageup`, `pagedown` and `delete`, and list the tokens in
`tool/interactive/README.md`.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 `left`, `right`, `home`, `end`, `pageup`, `pagedown` and `delete` are tokens
- [x] #2 the README lists every token the sender knows
- [ ] #3 the TASK-160 cases say `right` where they mean Right
  - open: those cases are on `PR-ti4-by-sonnet-task-160`, outside this stack; change `l` to `right` there after both merge
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] a case that sends each new token runs in a window and the status shows the effect
  - verified 2026-12-09 in the real window (Ops branch `PR-ti5-sonnet-task-303`, `verify-key-tokens`,
    stack on `PR-ti5-sonnet`; not merged): home, end, left, right and delete changed the Tasks filter
    text as expected. Page up and page down were only accepted by the sender; their effect in a list
    was not checked

## Notes

- 2026-12-22: `verify-key-tokens` verified in the real window (Ops `da338b1`).
