# Tasks

Build slices match the backlog. Order: the backend first, the picker next; Changes, Pull request
and the History filter in parallel after the picker; auto-fetch last.

## 1. Build

- [ ] 1.1 **TASK-257**: `remoteBranches()` (cached until remote refs move) and `fetch({remote})`
      in both backends, `branches()` unchanged; relay fetch async; bounded, non-interactive,
      TASK-205 preflight
- [ ] 1.2 **TASK-259**: the shared picker in place of `RevPicker` in Pull request and Changes:
      sections, fold in Changes only, filter, F5 and the button
- [ ] 1.3 **TASK-260**: Changes Detach / Track it / Ask; the per-repo pref helper and both
      settings
- [ ] 1.4 **TASK-261**: Pull request remote base and head; merge and rebase only when both are
      local; the fast-forward bar (also in Changes, TASK-260)
- [ ] 1.5 **TASK-262**: History ref filter (ticks per repo) and labels for every remote
- [ ] 1.6 **TASK-263**: History auto-fetch while shown; header note

## 2. Verify

Hands-on lists live on each backlog task (`## Verify`). Cross-check before archiving:

- [ ] 2.1 Pull request compares two remote refs; merge dimmed
- [ ] 2.2 Changes: detach by default; stash guard; Track it for one repo only; clash refused
- [ ] 2.3 History: default graph; two ticks; labels for a non-origin remote
- [ ] 2.4 History fetches on show and after 5 minutes; offline note only; nothing in other modes
