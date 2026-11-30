# Tasks

## 1. Build

- [x] 1.1 look for an AsciiDoc-to-HTML package in Dart: pub.dev has none (search "asciidoc" gives
  `rimu`, highlighters and unrelated names), so the converter is ours
- [x] 1.2 `packages/ops_asciidoc_on` / `_off` (the converter, drawn with `ops_html`);
  `make configure asciidoc=on|off`, and `-AsciiDoc on` in `tool/release_steps.ps1` and the release
  workflow
- [x] 1.3 `DocKind.asciidoc`; `.adoc` and `.asciidoc` render like markdown, with the same switch
- [x] 1.4 links: `xref:` and `<<file#id>>` open in the preview with back / forward; web links go out;
  an anchor in the same file does nothing; `include::` is not followed and says so
- [x] 1.5 tests (the converter's shapes, rendered, the switch, an xref and back); `PLAN.md`;
  `CLAUDE.md`'s list of option-on builds

## 2. Verify

- [x] 2.1 `flutter analyze` clean (the three accepted infos); tests green: `asciidoc_test` (17),
  `preview_pane_test` (4), and `preview_test`, `preview_links_test` and `add_ignore_view_test` run
  with `asciidoc_test` (52 in all)
- [x] 2.2 the off build: `make configure asciidoc=off` analyzed, its converter tests and the pane's
  AsciiDoc test skip, the rest pass
- [ ] 2.3 in the app: highlight a real `.adoc` file, read it rendered, click an xref and come back
  with the mouse's back button (left for the hands-on pass; the same paths are checked by test)
