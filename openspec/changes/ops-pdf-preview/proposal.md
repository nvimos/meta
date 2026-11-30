# ops PDF preview

Status: Done (backlog TASK-194)

## Why

Add and Ignore's preview can draw PDF pages through `pdfrx` (PDFium), ported from Purrage. The
library builds PDFium natively, which made every build slow, so it became an optional build
(`packages/ops_pdf_on` / `ops_pdf_off`, `make configure pdf=on|off`).

The release builds now have PDF on: `make single`, `make release` and the release workflow
(`release.yml`) turn every build option on (PDF, Markdown, HTML) and the local targets switch PDF
back off when done (2026-11-28). Everyday builds and tests keep PDF off, so they stay fast.

What is missing is a check. Nothing builds the PDF variant before a release does, and nothing
renders a page with pdfrx. On 2026-11-19 a release went out with PDF on that nobody had tried, and
it was set back to a prerelease. The weekly release workflow builds unattended, so a broken pdfrx
build, a plugin that is not registered, or a renderer that throws would ship without anyone seeing
it.

## What Changes

- a sample PDF fixture (small, checked in) and a test that renders its first page in the preview
  with PDF on: the page is drawn, its size is right, no error pane
- a CI job that runs `tool/configure.ps1 -Pdf on`, then that test, on Windows; it fails the
  workflow when the PDF build or the render breaks
- the release workflow builds only after that job is green; it already builds with PDF on
- everyday builds and tests stay PDF off (`dev`, `live`, `run`, `test`, `snappy`, `snappy-app`,
  the test workflow's normal job); `make configure pdf=on` stays for trying PDF by hand
- the stub (`ops_pdf_off`) stays as the fallback for builds without PDF

## Scale

PDF is a small feature, one preview adapter among several. Its test is one test, not a gate of its
own: it runs in its own job only because it needs the PDF build, and a release waits on it the same
way it waits on every other test.

## Decisions

- 2026-11-19: the CI test is the check; no manual checklist is required before PDF ships
- 2026-11-19: the promote flow is a separate change: `ops-release-promote`
- 2026-11-28: everyday builds and tests run fast, and PDF doesn't need testing all the time:
  everything has PDF off except `make single`, `make release` and the release workflow, which turn
  every option on
- 2026-11-28: the CI check stays wanted, also with the release builds already on
- 2026-11-28: the fixture is a small checked-in PDF of 3 pages (a known size and its own mark
  each), so later page features in the preview have something to test
- 2026-11-28: the test is an integration test (`flutter drive`) on the Windows app built with PDF
  on, so it checks the plugin registration and the real PDFium dll, not only the preview logic
- 2026-11-28: the PDF job runs only before a release, in `release.yml` next to its test stage, not
  on every push
- 2026-11-28: a failing PDF job means no release that week (the build needs it); no fallback to a
  PDF-off release
- 2026-11-28: `PLAN.md` and `CLAUDE.md` describe the check now, marked as planned

## Impact

- `nvimos-ops/test/fixtures/`: the sample PDF
- `nvimos-ops/integration_test/`: the PDF render test (a separate file, so the PDF-off test runs
  never load it)
- `nvimos-ops/.github/workflows/release.yml`: a PDF job (configure PDF on, `flutter drive` the
  test); the build needs it; the configure step with every option on is already there
- open: CI time for the PDFium build, and whether `flutter-action`'s cache keeps it
