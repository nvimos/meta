---
id: TASK-338
title: "v1.1 low-level hook activity tracking (injected filter + watchdog + grace)"
status: Done
assignee: []
labels:
  - project:away
  - go
  - idle
created_date: '2026-12-14'
milestone: away core stable
milestone_id: m-5
dependencies: [TASK-337]
ordinal: 338000
priority: medium
---

Written by: PM session (OpenCode), 2026-12-14

## Description

Implement the v1.1 hook-based input tracking behind the idle seam (away-spec §7.3,
§9, §12; probe code in tool/probe/hooks):

- Windows low-level hooks WH_KEYBOARD_LL / WH_MOUSE_LL; count only non-injected input
  (filter LLKHF_INJECTED 0x10, LLKHF_LOWER_IL_INJECTED 0x02, LLMHF_INJECTED 0x01,
  LLMHF_LOWER_IL_INJECTED 0x02).
- Hook callback timestamps/classifies, runtime.LockOSThread; 300 ms watchdog that
  reinstalls a silently unhooked hook and logs it.
- Feed the existing activity grace logic through IdleSource.LastRealInput; keep
  GetLastInputInfo fallback and non-Windows stub.
- Wire production Windows idle source to the hook source; update gate_mode/log and
  spec §7.3/§9 in same commit.
- Tests written (unit-testable parts) but not run per Project Director pause; go build
  and gofmt clean. Live checks are run by an away job (or the
  Project Director) through any away-scheduled target (Project Director, 2026-12-15).
