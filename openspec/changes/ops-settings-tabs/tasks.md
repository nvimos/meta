# Tasks

## 1. Build

- [x] 1.1 Settings is three tabs (Opening, Files, Window) holding the sections listed in the proposal, every current control kept
- [x] 1.2 the open tab is saved in Prefs under settingsTab and restored on the next open
- [x] 1.3 a half-typed editor command survives a tab switch; an out-of-range wheel step is still refused
- [x] 1.4 each tab has the pointer cursor and a tooltip; Left and Right move tabs only when the tab row has focus

## 2. Acceptance

No hands-on checks. The user asked not to try these in the app.

- [x] 2.1 a widget test opens Settings, finds the editor on Opening, and does not show the delete rows there
- [x] 2.2 switching to Files and back leaves the unsaved editor command in the field
- [x] 2.3 a new Settings state over the same prefs opens on the tab that was saved
