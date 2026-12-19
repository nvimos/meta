---
id: TASK-406
title: 'nvim config: install on Linux in WSL and rerun the suite'
status: To Do
assignee: []
created_date: '2026-12-19'
labels:
  - project:nvim-config
  - release26-final-spring
milestone: release26
milestone_id: m-0
priority: high
ordinal: 406000
---

## Description

Change: `release26-final-spring` (openspec/changes/release26-final-spring).
Source tasks (their Needs Test / Verify boxes): TASK-82, TASK-86.

Lumix means Linux. Test it in the WSL distro `alma`: put the config at `~/.config/nvim` (clone or copy; the checkout stays untouched), install Neovim and the tools the tests need, run the install script (TASK-116 dry-run part is done) and the whole test suite there. Call Linux with `wsl.exe -d alma -u <user> --cd ~ --exec <cmd>` (`WSL_UTF8=1`, `MSYS_NO_PATHCONV=1` in Git Bash). Fix what is Windows-only in a lane worktree: the pwsh test runner, `wsl.exe` calls, the WSL PHP path.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 the config loads headless in alma with no startup error
- [ ] #2 the test suite runs there (a POSIX way to run it exists, e.g. a sh runner or pwsh installed) and the result is recorded: passes, fails, skips with reasons
- [ ] #3 TASK-82 acceptance boxes (#1 .. #5) are proved or left open with a reason; TASK-86 Verify boxes likewise
- [ ] #4 the alma distro is left as found, or the install is recorded so it can be repeated
<!-- AC:END -->
