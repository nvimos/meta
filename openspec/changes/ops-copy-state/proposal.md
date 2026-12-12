# copy the UI state as text

Tags: ops, debug
Status: Needs Test, for TASK-314.

## Why

I want to show an agent what the app shows me and ask about it: what I don't understand, what I
want changed. Describing a screen in words is slow and loses detail, and a screenshot is not
something I can cut lines from.

## The idea

- A debug build has a Copy state button in the status bar, beside Inspect and the bug button.
- It puts on the clipboard: a header (focus, mode, the mode's own state), then the visible text,
  pane by pane, one screen line per line.
- It reads what is rendered, not the app's data: what is shown wrong is copied wrong.

## Use cases

- In Tasks, Inbox, a row says something I don't expect. I click Copy state, paste into the chat and
  write "the third row should be Needs Test, not To Do".
- The list shows more tasks than I expect. The header says which project the list is filtered to,
  so the paste answers that with it.

## Technical

- `lib/ui/ui_dump.dart`: `dumpUi` walks the onstage element tree and reads `RenderParagraph` and
  `RenderEditable`; `UiRegion` names a pane, `UiDumpSkip` leaves a subtree out.
- Named panes: mode rail, header, status bar, dialog; Tasks: facets, task list, task detail. The
  other modes' panes come together under `screen`; naming them is a follow-up.
- Icons, colors and layout faults don't show in text: a screenshot is still the way for those.
