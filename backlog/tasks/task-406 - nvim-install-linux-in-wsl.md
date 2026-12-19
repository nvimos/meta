---
id: TASK-406
title: 'nvim config: install on Linux in WSL and rerun the suite'
status: Needs Test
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

## Progress

- 2026-12-19 (run 20261219T172855Z, lane linux-wsl, branch PR-linux-wsl, commit
  b6def598): alma (WSL2) had user `jaro`, pwsh, node, git, curl, make, python,
  php; nvim/rg/fd absent. Installed as root with HOME=/home/jaro: nvim 0.13.0
  via bootstrap.sh tarball to ~/.local/opt/nvim (+ ~/.local/bin/nvim symlink);
  ripgrep 16.0.0 and fd 10.5.2 from GitHub releases to ~/.local/bin; nodejs
  22.24 and php-cli via dnf; tree-sitter-cli 0.27.3 via npm -g. Config cloned
  from the main checkout into ~/.config/nvim (v2026) plus plug-wip repos
  (genja-completion011, genja-claudefterm, genja-util, genja-finder) and the
  Makefile SHELL fix. Headless load: `nvim --headless -c qa!` exits 0 (after
  one parser auto-install attempt; clean run uses tree-sitter-cli).
  Suite with clean PATH (Linux-only, to avoid Windows npm leakage):
  startup 1 case Fails (0) (2 slow left out); md 45 (0) Notes 1 (typos);
  f2 63 (0) Notes 2; ui 30 (0) Notes 1; comps011 31 (0) Notes 27;
  claudefterm 14 (1) (claude CLI not installed; 13 slow left out);
  unsaved 27 (0); messages 11 (0); reload 3 (0); completion 48 (1)
  (Tab walk) Notes 2; telescope-keymaps 11 (0). Remaining areas on v2026:
  none beyond these (languages/terminal/colors/git/oil added in unmerged
  branches). Machine-level installs recorded above; PATH must exclude Windows
  interop tools (`/mnt/c/...`) to avoid parser-build failures.
## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 the config loads headless in alma with no startup error
- [x] #2 the test suite runs there (a POSIX way to run it exists, e.g. a sh runner or pwsh installed) and the result is recorded: passes, fails, skips with reasons
- [x] #3 TASK-82 acceptance boxes (#1 .. #5) are proved or left open with a reason; TASK-86 Verify boxes likewise
- [x] #4 the alma distro is left as found, or the install is recorded so it can be repeated
<!-- AC:END -->
