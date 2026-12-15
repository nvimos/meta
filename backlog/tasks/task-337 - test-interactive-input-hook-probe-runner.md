---
id: TASK-337
title: "test-interactive runner for the input-hook probe (Q3/Q4/Q5)"
status: Done
assignee: []
labels:
  - project:away
  - go
  - cli
created_date: '2026-12-14'
milestone: away core stable
milestone_id: m-5
dependencies: []
ordinal: 337000
priority: medium
---

Written by: PM session (OpenCode), 2026-12-14

## Description

Add Makefile target `test-interactive`: print instructions and run the input-hook
logger interactively for Q3, Q4 and Q5.

- Q3 keyboard: test all AHK send modes (SendInput, SendEvent, SendPlay, Send, SendRaw,
  SendText) and record LLKHF_INJECTED / LLKHF_LOWER_IL_INJECTED flags; real hardware
  keys as reference.
- Q4 mouse: AHK click injected flag (LLMHF_INJECTED 0x01 / lower-IL 0x02).
- Q5 hook interaction: run both baseline (no hook) and installed (hook) sequences and
  compare arrival/order/completeness automatically.
- AutoHotkey is installed on this machine; target prints clear instructions and runs the
  logger; Project Director-gated live checks. Update `tool/probe/CHECKLISTS.md` Q3–Q5
  to use the target. No layout/exact-output tests (presence/build only; tests paused).
