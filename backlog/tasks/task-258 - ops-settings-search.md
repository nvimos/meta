---
id: TASK-258
title: 'ops: search the settings, the page filters to what matches'
status: Needs Test
assignee: []
created_date: '2026-12-03'
labels:
  - project:ops
  - ui
  - settings
milestone: Q1 2027
milestone_id: m-3
dependencies: []
ordinal: 258000
---

## Description

OpenSpec change `ops-settings-search`. A search field at the top of the Settings mode searches every
setting's label, description, choices, tab name and extra words; while it has text the page shows
only the matching settings, from all tabs, grouped by tab, with the matches highlighted and the
controls working in place. Clearing it brings the tabs back. Every setting becomes an entry in one
list, so the tabs and the results come from the same data.

When TASK-260 has landed, typing `remote` should find the two `ops-remote-branches` settings
(Detach / Track it / Ask, and History auto-fetch) via label or description — keep that in the verify
list once those entries exist. No hard dependency: search works on whatever settings are registered.

## Checks

- [ ] settings as data (`SettingEntry` list); the tabs built from it, nothing lost
- [ ] the match in `SettingsState`: words in any order, prefixes, choices, extra words, tab names
- [ ] the field, the results grouped by tab, highlights, "no setting matches"
- [ ] `/` to the field, Escape and the clear button restore the tab; keys in Help and `PLAN.md`
- [ ] tests: the match, filtering across tabs, a control in the results, every entry findable by
      its label, `expectStableFocusWhileTyping`

## Verify

Hands-on checks, kept apart from the build steps.

- [x] `/` then `pdf` shows only the PDF setting; unticking it there works
- [x] a word that is only in a description finds the setting, highlighted
- [x] Escape brings back the tab that was open before
- [x] a query with no match says so, and the tabs come back when it is cleared
- [x] after TASK-260: `remote` finds the two remote-branches settings

## Notes

- 2026-12-19 (TASK-409, run 20261219T121849Z, branch `PR-verify-remote-branches`, commit `1516e7c`): `tool/interactive/cases/verify-settings-search.ps1` updated and verified 8/8 in `results/verify/verify-remote-branches/report-13.md`: `/` to field, `pdf` only Preview, clicking the PDF row in the results writes `flags.previewPdf` in the throwaway state.json, `recycle` (description-only) finds Delete, `remote` finds both Picking a remote branch and Fetch remotes automatically in History, `zzz` says "No setting matches zzz", Escape restores Files tab and tabs return after no-match. Highlight is shown in the screenshots (report-13 pngs). Widget/plain proof: `test/settings_test.dart` (12 passed) includes every entry findable by title, control in results works, clear button brings tabs back, `expectStableFocusWhileTyping`; `make analyze` clean.
