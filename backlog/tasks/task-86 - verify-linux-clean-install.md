---
id: TASK-86
title: 'verify linux clean install'
status: Needs Test
assignee: []
created_date: '2026-11-08'
labels:
  - project:nvim-config
  - c-users-jazzo
  - cleanup-release-2026
dependencies: []
ordinal: 86000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

verify a clean-machine install on Linux, not just Windows

- tests/startup covers a clean clone on Windows only

From `legacy/todo-cleanup-release-2026.md`, section "cleanup release 2026".
- manual install tests from `legacy/nvim-config/todo-2026.md` (2026-11-08)

## Acceptance Criteria

- [ ] #1 test on a termux
- [ ] #2 test on a VPS / free shell
- [x] #3 try it in an isolated NVIM_APPNAME profile (all XDG dirs isolated instead)

## Progress

- 2026-12-06: not done: needs a Linux or WSL machine, and none was used in this round. What could be checked from here:
  `bootstrap.sh` (TASK-116) passes `sh -n`; `tests/Makefile` still sets `SHELL := pwsh.exe`, so the tests will not run on
  Linux as they are (found in `dependencies.md`); nvim-treesitter `main` wants Neovim 0.12+.

- 2026-12-06 (WSL, AlmaLinux 10 distro `weasel-ddev`; branch `PR-linux-clean-install` in the nvim repo, one commit
  `0aeb4bf`, cut from `PR-release26-cleanup`, not merged, not pushed):
  - clean clone of `v2026` into a scratch `XDG_CONFIG_HOME` (all four `XDG_*` isolated, official Neovim 0.12.7 tarball
    in `/tmp`; nothing of the real home touched; scratch removed afterwards)
  - found: `lua/genja/map-zero.lua` had `! vim.o.wrap` (also number, spell), not valid Lua: "cannot load «genja.map-zero»"
    on every start, on Windows too, and the stable keymaps never loaded. Fixed with `not`. All 351 tracked Lua files now
    parse (the two failures are the deliberate bad samples in `tests/comps011/samples`)
  - after the fix: lazy cloned the 84 plugins, treesitter parsers downloaded, the headless start printed no messages
  - `tests/startup` ran there with mini.test directly (`nvim --headless --noplugin -u tests/minimal_init.lua`, no pwsh):
    clean-clone cases pass, the 1 s startup limit failed once cold (runs 998, 1320, 1338 ms)
  - `bootstrap.sh --dry-run` on both distros: dnf's `neovim` is 0.10.1 (EPEL), too old, and the script installed it and only
    then complained. It now unpacks the official tarball into `~/.local/opt/nvim` on apt and dnf (tested for real with an
    isolated HOME and a stub sudo); real `sudo dnf install` not run; Termux, a VPS and apt not tried
  - `install.md` says what was tried

- 2026-12-19 (run 20261219T172855Z, TASK-406): alma install used as the clean
  Linux check; config loads headless and the suite runs (recorded in task-406).
  TASK-86 Verify boxes (merge PR-linux-clean-install, real Debian/Ubuntu/Termux,
  timing) stay open for the Project Director; counted task wins over the
  waiting-list item.

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] merge `PR-linux-clean-install` (after `PR-release26-cleanup`) and `<Space>tw` toggles wrap on Windows
- [ ] on a real Debian or Ubuntu (or Termux): `./bootstrap.sh`, then `nvim` starts clean
- [ ] `make test D=startup` timing on a warm second run stays under 1 s on Linux

**Decision (review):** AC #1 (Termux) and #2 (a VPS) were left unchecked: WSL stands in for a clean Linux machine, which
the user said is enough for this task, but apt and Termux paths of `bootstrap.sh` are still unrun. AC #3 (isolated
`NVIM_APPNAME`) was met by isolating all `XDG_*` instead, which covers more. The tarball step is only for apt and dnf;
pacman and Termux keep their packages (current there). The status is Needs Test, not Done, until the hands-on checks pass.

## Original notes

```markdown
- [ ] verify a clean-machine install on Linux, not just Windows (2026-11-08)
  - tests/startup covers a clean clone on Windows only
```
