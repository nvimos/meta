---
id: m-0
title: "release26"
due_date: "2026-12-28"
---

## Description

Milestone: release26

## Notes

- 2026-12-14: TASK-41 (`make gather`, nvim config) is postponed to the final
  pre-release run. It is the full 301-case gather with slow cases, so it runs once
  everything else is ready, not per change. Current result: 7 failures, including
  two linters missing on this machine (drupal-check, eslint).
