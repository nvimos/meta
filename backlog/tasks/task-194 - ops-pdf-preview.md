---
id: TASK-194
title: 'ops PDF preview: test the PDF build, then ship it'
status: Done
assignee: []
created_date: '2026-11-19'
labels:
  - ops
  - frontend
  - ci
dependencies: []
ordinal: 194000
milestone: release26
milestone_id: m-0
---

## Description

ops: the PDF preview (pdfrx) is an optional build. Everyday builds and tests have PDF off; `make single`, `make release` and the release workflow build with it on. Nothing checks the PDF build before a release: a CI job builds it and renders a sample PDF page, and the release waits on it.

Change: `openspec/changes/ops-pdf-preview/`

## Acceptance Criteria

- [x] #1 PDF off in everyday builds and tests; on in `make single`, `make release` and the release workflow
- [x] #2 a CI job builds with PDF on and renders a sample PDF page
- [x] #3 the release workflow builds only once that job is green
