# Tasks

## 1. Build

- [x] 1.1 `deadRules`: negation under an excluded folder (same file and files above), negation with
  nothing to re-include, duplicate line; undecidable shapes left alone
- [x] 1.2 the lines pane marks dead lines (muted, struck through) with the reason as tooltip
- [x] 1.3 PLAN.md (Add and Ignore)

## 2. Verify

- [x] 2.1 unit tests per shape, literal and wildcard, and the shapes that must not be marked
  (`test/dead_rules_test.dart`; the panes over a temp repo in `test/ignorefile_test.dart`)
- [ ] 2.2 in the app: write `build/` then `!build/keep.txt`, see the second marked; change the first
  to `build/*` and the mark goes (left for the hands-on pass; the same shapes are checked by test)
