# settings in tabs, not one long list

Tags: settings, ui
Status: Done, for TASK-233. Built 2026-11-28 (ops `d88c94d`); every criterion is a widget
test and they pass (2026-11-30, `test/settings_test.dart`).

## Why

Settings in Ops is one long page. Nine headings sit in one scrolling list, in this order: the editor, the terminal, what a folder opens in, delete, confirm, the wheel step, the PDF preview, how far the crawl looks, and the hidden modes on the rail. Each heading has its rows under it, and that is the whole page.

I open Settings to change how a file opens, and delete, the wheel, and the rail are on the same scroll. I have to move past them to be sure I have seen the page, or scroll back up to find the editor again. Nothing is missing, and every choice already saves at once, but the page does not look organized. I asked for it to be rearranged so it is neat, not one scrolling list of every section. Tabs are the shape that fits.

## The idea

The page becomes three tabs. Opening holds the editor, the terminal, what a folder opens in, and how far the crawl looks. Those are how I get into a project and how a file opens. Files holds delete, whether delete asks first, and the PDF preview. Those are what happens to a file I am looking at. Window holds the wheel step, and the hidden modes with Reset the rail. Those are how the window moves and which modes are on the rail.

A short tab is fine. Window is shorter than Opening, and that is all right. I do not want a heading invented so the three tabs look the same length.

Nothing about what a choice does changes. There are no new settings, and none are removed. Every choice still saves at once to the same state file, `%APPDATA%/nvimos/state.json`, and applies without a restart. The header refresh, which looks for editors and terminals again, stays in the header, so it works whichever tab I am on.

The tab I was on is remembered in that same state file. A restart opens the same tab. Switching tabs does not save or discard a half-typed editor command. The field keeps what I typed, and Save still writes it when I press it. If I type a wheel step outside 2 to 1000, the error stays under the field when I leave Window and come back. The bad number is still not saved.

The page is mouse first. Each tab is a clickable control. The pointer is the hand, and a tooltip says what the tab holds, not only its name. The keys Settings already has stay. Left and Right move between tabs only when focus is on the tab row. They do not take Left and Right away from a text field, where those keys still move the caret.

In short: Settings is three tabs, Opening, Files, and Window, instead of one long list. The open tab is remembered. A half-typed command and a refused wheel step survive a switch, and the mouse can do the whole page.

## Use cases

I am using Ops on a project called `webshop`. Settings is where I say which editor opens a file, and what happens when I delete one.

### I open Settings and find the editor

`webshop` is open. I want the editor command, the field that takes `{file}` and `{line}`. Today Settings is one list, so the editor sits above delete, confirm, the wheel, the preview, the crawl, and the rail modes. I scroll to be sure I am in the right place, and the delete rows are on the same page as the editor. With this change I open Settings and I am on Opening. The editor, the terminal, what a folder opens in, and the crawl depth are there. The delete rows are not. I do not scroll past the rail to find the editor. That is what the Opening tab is for.

### I switch tabs and the command is still there

I am still on Opening, in the editor command field. I have typed `code -g {file}:{line}` for `webshop` and I have not pressed Save. I click Files to check whether delete goes to the trash. Today there is no other tab, so the field just stays on the long page. With this change the field is not thrown away when I leave Opening, and the switch does not write the command either. I click back to Opening and `code -g {file}:{line}` is still in the field, still unsaved. Save writes it, the same as it does today.

### I restart and the same tab is open

I was on Files, looking at delete and the PDF preview for `webshop`, and I quit Ops. Today a restart always opens the same long list from the top, so I land on the editor whether or not that was what I was doing. With this change the open tab is written to the state file when I switch. I start Ops again, open Settings, and Files is the tab that is showing. I do not have to click back to where I was.

### A wheel step outside 2 to 1000 is still refused

On Window I type 5000 in the wheel step. One Shift+wheel notch should move between 2 and 1000 rows, and 5 is the default until I choose otherwise. Today a number outside that range is said under the field and is not saved. That must stay. I click over to Files and back to Window. The field still shows 5000, and the error is still under it. The saved step, the one `webshop`'s lists actually use, is unchanged. Coming back to the tab does not quietly accept the bad number.

### The page still works with the mouse only

I do not use the keyboard for this. I open Settings, and the three tabs are buttons. The pointer changes to the hand when I rest it on Opening, Files, or Window. The tooltip on Files says what that tab holds, delete, confirm, and the PDF preview, not only the word Files. I click Window, change nothing, and click Opening. The editor rows, Save, Use the detected one, and Test are there, and the header refresh still looks for editors and terminals again. I never needed a key. If I do click into the command field, Left and Right still move the caret. They move between tabs only when focus is on the tab row.

## How the page is built

The page is `lib/ui/settings_view.dart`. Today `_page` is one `ListView` of nine section headings and their rows. It becomes a tab row under the existing header, plus the body of the selected tab. The header refresh stays where it is and still calls detect, so it looks for editors and terminals again from any tab.

The three tab ids are `opening`, `files`, and `window`. Opening shows EDITOR, TERMINAL, FOLDERS, and CRAWL, in that order. Files shows DELETE, CONFIRM, and PREVIEW. Window shows WHEEL and MODES, including Reset the rail. The rows, choices, and buttons inside each section stay as they are. A tab is not padded with an empty section to match the others.

The open tab is a string in Prefs under the key `settingsTab`, in the same `settings` map as the other Settings text in `%APPDATA%/nvimos/state.json`. It is read with `Prefs.text` and written with `setText` when the tab changes, the same immediate save as the other choices. A constant next to the other keys in the `Settings` class holds the name. The values are the three ids. A missing key, or a value that is not one of them, opens `opening`.

```json
"settings": { "settingsTab": "files" }
```

The editor command's controller already lives on the page state, not inside the list. It stays there, and the wheel field's typed text and its range error stay with the page too, so leaving a tab does not rebuild those fields empty and does not write them. Save still writes whatever is in the command field. A wheel step outside 2 to 1000 is still said under the field and still not saved.

Each tab is a button with the pointer cursor (`SystemMouseCursors.click`) and a tooltip that names the contents, not only the tab. Opening: "Editor, terminal, what a folder opens in, and how far the crawl looks." Files: "Delete, confirm, and the PDF preview." Window: "The wheel step, and which modes are on the rail." The tab row has its own focus. Left and Right are handled there, and only there, and they stop at the first and last tab. The page's existing keys stay: Tab and Left on the page body still hand focus to the rail. A text field keeps Left and Right for the caret.

PLAN.md's Settings mode section gains a sentence that the page is three tabs and the choice is remembered. It does not rewrite what each setting does.

The checks are widget tests, not a hands-on pass. One opens Settings, finds the editor on Opening, and does not find the delete rows there. One switches to Files and back and still has the unsaved editor command. One builds a new Settings state over the same prefs and opens on the tab that was saved.

## Impact

`lib/ui/settings_view.dart`, Prefs (the `settingsTab` string), and PLAN.md's Settings mode section. No change to what a setting does, to detection, or to the other keys in the state file.

## Open questions

The grouping above is the recommendation. An alternative is four tabs, with the crawl slider alone on its own tab, so Opening is only the editor, the terminal, and what a folder opens in. I lean toward three, because a tab that only holds the crawl slider looks empty, and crawl belongs with opening a project: it is how far Ops looks when I start from a folder near `webshop`, not a separate kind of choice.
