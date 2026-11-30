# Tasks

## 1. Build

- [ ] 1.1 Decide the open questions that block the first cut (scope of events, link vs text, undo,
      copy format, snackbar, persistence)
- [ ] 1.2 Record an auto-Done (and any other agreed auto-status) as a Log entry from the workspace
      path, with enough data for title, detail and a task id
- [ ] 1.3 Log UI: show the entry; detail offers a jump to the task (if that is the decision) via the
      shell's existing open-task path and Nav back
- [ ] 1.4 Copy-session control on Log (format and scope per decisions); keep Clear as it is
- [ ] 1.5 Tests: last Verify tick → Done adds a Log entry; undo behaviour per decision; copy output
      shape; no disk write in v1 if that stays the rule
- [ ] 1.6 PLAN.md: Log lists session completions; Tasks auto-status mentions the Log line

## 2. Verify

- [ ] 2.1 Tick the last Verify box on a Needs Test task: snackbar still appears, Log shows the
      completion, opening the detail reaches the task again
- [ ] 2.2 Copy session and paste somewhere: the completion line is present and readable
- [ ] 2.3 Restart the app: v1 Log is empty again (unless we chose Prefs persistence)
