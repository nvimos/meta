# Tasks

## 1. Build

- [x] 1.1 Tasks mode filter syntax (commit `7062b64`): `lib/tasks/browser.dart`,
  `lib/tasks/browser_query.dart`, `lib/query_filter.dart`.
- [x] 1.2 Branch picker: `lib/state/branch_picker.dart`.
- [x] 1.3 Repos / Directories: `lib/state/repos.dart`.
- [x] 1.4 Add Ignore: `lib/state/add_ignore.dart`.
- [x] 1.5 History: `lib/state/history.dart`.
- [x] 1.6 Local browser: `lib/local/browser.dart`.
- [x] 1.7 Settings: `lib/state/settings.dart` (prefix fallback kept).
- [x] 1.8 Documentation: `doc/implementation/task-mode-input-filter.md`.

## 2. Verify

- [ ] 2.1 Run the existing suites for the touched states (branch picker, settings, history, repos).
- [ ] 2.2 Try `foo|bar`, `TASK-{407..413}` and a regex in History, the branch picker and the folder
  filters by hand.