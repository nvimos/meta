---
id: TASK-353
title: 'away idle: low-level input hook only while a --ui job runs'
status: Done
assignee: []
created_date: '2026-12-15'
labels:
  - project:away
dependencies: []
ordinal: 353000
milestone: release26
milestone_id: m-0
priority: high
---

## Description

tick-all installs system-wide WH_KEYBOARD_LL/WH_MOUSE_LL hooks for its whole
lifetime; they make the Project Director's keyboard lag. Default idle source
becomes GetLastInputInfo only (passive). The hooks are installed only while a
job added with `--ui` (interactive tests that send keys) runs, and removed when
it ends. Approved by the Project Director 2026-12-15 (bug fix, freeze exempt).
Later optimisation of the hook itself: openspec change `away-hook-callback-fast`.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 No hook installed when no --ui job is running (tick-all idle, gate, non-UI runs)
- [ ] #2 Hooks installed at --ui run start, removed at its end (also on kill/cancel)
- [ ] #3 Non-UI runs use GetLastInputInfo for the gate and the activity stop
- [ ] #4 Tests via seams; `away-spec.md` and `--ui` help text state the hook rule
<!-- AC:END -->
