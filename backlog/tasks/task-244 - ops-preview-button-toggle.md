---
id: TASK-244
title: 'ops Add and Ignore: the Preview button toggles rendered and raw, replacing the switch'
status: Done
assignee: []
created_date: '2026-12-01'
labels:
  - ops
  - frontend
  - add-ignore
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 244000
priority: low
---

## Description

Part of the OpenSpec change `ops-polish-2026` (milestone release26).

ops: above the side pane of Add and Ignore sit the Ignore rules and Preview buttons, and the preview
has its own Rendered / Text switch. The switch goes; the Preview button does both.

- with the pane on another view, a click shows the preview, as before
- with the preview shown, a click switches between rendered and raw text
- the button says which is shown: `Preview rendered` or `Preview raw`
- without a document to render it says `Preview` and a second click changes nothing
- the choice is remembered, as before; `v` and the header icon still show and hide the pane

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 the Rendered / Text switch is gone
- [x] #2 the first click on Preview opens the preview; further clicks flip rendered and raw
- [x] #3 the button's label and tooltip follow what is shown
- [x] #4 the choice survives another file and a restart
- [x] #5 `PLAN.md` and tests cover it
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] highlight a markdown file, click Preview twice: rendered, then raw, the label following
- [x] a plain text file: the button says `Preview`
- [x] restart on raw: it is still raw

Checked 2026-12-09 (Ops `b7d8ab3`): widget tests (`preview_pane_test`, `add_ignore_view_test`); "restart" is the view built anew over the saved setting.
