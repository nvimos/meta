# ops: search the settings

Tags: ops, ui, settings
Status: Open proposal (backlog TASK-258, milestone Q1 2027)

## Why

The Settings mode holds its settings in three tabs (Opening, Files, Window), and more are coming:
`ops-remote-branches` alone adds two. To change one I have to know which tab it is on, or open each
tab and read. "Where was the tooltip distance?" is a tour of the tabs.

Modern apps answer this with a search field at the top of their settings: type a word, see only the
settings that match, wherever they live. Ops should do the same.

## The idea

A search field at the top of the Settings mode, above the tabs.

- everything a setting says is searched: its label, its description or note, the names of its
  choices (Detach, Track it, Ask), its tab's name, and a few extra words a setting may carry for
  what people call it ("scroll" for the wheel step, "hover" for the tooltip distance)
- while the field has text, the tabs step aside: the page shows only the settings that match, from
  every tab, grouped under their tab's name, in the order the tabs show them; a section with no
  match is not shown at all
- the matched words are highlighted in the label and the description
- every shown setting works as it does in its tab: a checkbox can be ticked, a field edited, right
  there in the results
- no match: one line, "No setting matches *wrap*", and the field keeps its text
- clearing the field (the clear button, or Escape in the field) brings the tabs back, on the tab
  that was open before
- the match is forgiving: case-insensitive, every word of the query must appear somewhere in the
  setting (not as one phrase), and a word may be the start of a longer one ("tool dist" finds the
  tooltip distance)
- a key reaches the field from anywhere in the mode (`/`, as in the other modes' filters), and Down
  from the field goes into the results

## Use cases

- I want the PDF preview off. In Settings I press `/`, type `pdf`: one setting is left, under
  **Files**. I untick it there, Escape, and I'm back on the Opening tab where I was.
- I type `remote`: the two settings from `ops-remote-branches` show, though neither label starts
  with that word; "remote" is in their descriptions, highlighted.
- I type `scroll`: the wheel step shows; its label says "Wheel step", but it carries "scroll" as an
  extra word.
- I type `zzz`: "No setting matches zzz". I delete the text and the tabs are back.

## Technical

- every setting becomes data: a `SettingEntry` (id, tab, label, description, choice labels, extra
  words, and a builder for its control) in one list in `lib/state/settings.dart`; the tabs and the
  search results are both built from that list, so a new setting is searchable the day it is added
  and can't be forgotten. Today's `_Section` / `_Choice` / `_EditorRow` widgets become the entries'
  builders
- the match lives in `SettingsState` (`query`, `matches`), plain Dart a test can drive without
  widgets; the result list is cached on the query (it changes per key, not per frame) and built
  with a builder
- the field is a `TextField` with a `ClearButton` inside `Semantics(container: true)`, and its test
  uses `expectStableFocusWhileTyping` (CLAUDE.md, UI code); the highlight uses the same spans as
  Help's search (`lib/ui/help_view.dart`)
- the shell's plain keys are already ignored while the field has focus (`_typing()`); `/` and
  Escape go into the handler, `keyTable` and the Keys table in `PLAN.md`
- the debug bar gets a role for the field's `FocusNode` (`focusRoles`)
- tests: a unit test of the match (words in any order, prefixes, choices and extra words, tab
  names); a widget test that typing filters across tabs, that a control in the results changes the
  setting, and that clearing restores the tab; a check that every `SettingEntry` shows up for its
  own label (no setting unsearchable)
