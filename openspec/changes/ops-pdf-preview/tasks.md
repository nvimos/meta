# Tasks

## 1. Build variants

- [x] 1.1 the untested PDF release v2026-11-19 set back to a prerelease
- [x] 1.2 everyday builds and tests have PDF off (2026-11-28)
- [x] 1.3 `make single` and `make release` turn every option on and PDF back off when done
  (2026-11-28)
- [x] 1.4 `release.yml` configures every option on before its `flutter build` (2026-11-28)

## 2. Test

- [x] 2.1 a small checked-in sample PDF in `test/fixtures/`: 3 pages, each a known size and its own
  mark, so later page features in the preview (paging, a page count) have something to test
  (`sample.pdf`, 1.2 KB, written by `tool/sample_pdf.dart`)
- [x] 2.2 an integration test in `integration_test/` that runs in the PDF-on Windows app and draws
  the pages in the preview pane (each drawn, its aspect right, its colour; no error pane); passes
  locally (`make pdf-check`, 2026-11-28). It drives the pane, not Add and Ignore's Settings switch:
  the user's call, the pane is enough
- [x] 2.3 a `pdf` job in `release.yml` that configures PDF on and runs that test on Windows
- [x] 2.4 the `pdf` job passes on GitHub: `gh workflow run release.yml -f pdf_only=true` runs only
  it; passed on 2026-11-28 in 3 min (run 46188288512), test, build and publish skipped

## 3. Ship

- [x] 3.1 the release workflow's build needs the PDF job: a failure means no release
- [x] 3.2 `PLAN.md` and `CLAUDE.md` describe the check (2026-11-28)
