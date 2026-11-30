---
id: TASK-207
title: 'ops AsciiDoc preview: render .adoc like markdown'
status: Needs Test
assignee: []
created_date: '2026-11-23'
labels:
  - ops
  - ui
dependencies:
  - TASK-202
ordinal: 207000
---

## Description

ops: AsciiDoc files (`.adoc`, `.asciidoc`) render in the preview like markdown: the same Rendered / Text switch, links that open in the preview with back and forward. Likely converted to HTML in Dart and drawn by the HTML renderer the preview already has. A build option, `make configure asciidoc=on|off`.

Change: `openspec/changes/ops-asciidoc-preview/`.

On branch `PR-asciidoc-preview` (ops `15fca19`), stacked on `PR-dead-ignore-rules`, not merged.
Not stacked on `PR-markdown-links` (which does not exist yet): when both merge, `preview_adapters.dart`,
`preview_pane.dart` and `PLAN.md` may need a small conflict resolution.

There is no Dart AsciiDoc package, so the converter is ours (`packages/ops_asciidoc_on`): the common
subset to HTML, drawn by `ops_html`; `include::` is shown as not followed.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 an AsciiDoc file renders: sections, lists, tables, source blocks, admonitions
- [x] #2 the Rendered / Text switch covers it
- [x] #3 `xref:` links open in the preview with back / forward (the link reaches the trail as a
  DocumentLink; back and forward are the trail markdown and HTML already walk)
<!-- AC:END -->

## Notes

- 2026-11-30: merged into `main` (ops `15fca19`), checked by test; the look in the app is left.
