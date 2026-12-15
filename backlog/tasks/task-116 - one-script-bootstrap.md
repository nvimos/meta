---
id: TASK-116
title: 'one-script bootstrap'
status: Needs Test
assignee: []
created_date: '2026-11-08'
labels:
  - project:nvim-config
  - install
  - release
dependencies: []
ordinal: 116000
milestone: release26
milestone_id: m-0
priority: low
---

## Description

A serious install needs Neovim 0.11+, Git, curl, ripgrep, fd, Node, Python, PowerShell 7, GNU Make, Go, PHP,
a C compiler, Nerd Fonts, WSL, Docker and optional AI tools. Fine for the author's workstation, not a
portable "clone this and forget it" distro (outside review, `backlog/docs/doc-1 - cleanup-release-2026.md`).

Change: `openspec/changes/bootstrap-and-ci/`.

## Acceptance Criteria

- [ ] #1 write a bootstrap.sh
- [ ] #2 write a bootstrap.ps1

## Ranking

- ask: spec
- tokens: ~10k for the plan

## Decisions 2026-11-27

- this round: a dependency list per language (executables, Mason packages, treesitter parsers) and a CI plan; no scripts yet
- the parser column comes from TASK-212's per-language lists
- written in a background agent: PR branch `PR-bootstrap-plan` in meta

## Progress

- 2026-11-28: plan written (commit da0bb52): `openspec/changes/bootstrap-and-ci/dependencies.md`
  (base tools, optional tools, linters, one table per language: executables, Mason packages,
  parsers, extras) and `design.md` (CI plan: jobs, OS matrix, what can't run in CI); read from the
  code, nothing installed or run; no scripts yet
- found on the way: nvim-treesitter `main` wants Neovim 0.12+ and a tree-sitter CLI not from npm,
  the config says 0.11+ and uses npm's CLI on Windows; `tests/Makefile` uses `pwsh.exe`, so it
  won't run on Linux as is

## Progress

- 2026-12-06: `bootstrap.ps1` and `bootstrap.sh` written in the nvim repo (branch `PR-release26-cleanup`, commit a02b1a3;
  change `bootstrap-and-ci`, tasks 1.1 and 1.2). They install the base tools only (Neovim, git, curl, ripgrep, fd, make,
  C compiler, Node, Python, pwsh) and skip what is on PATH; `-Extra` / `--extra` adds Go and PHP, `-Optional` adds lazygit
  and glow; `-WhatIf` / `--dry-run` change nothing. `install.md` points at them. The `.sh` passed `sh -n`; the `.ps1`
  parsed and ran as `-WhatIf` (nothing missing on this machine). Neither ran an install; CI (1.3, 1.4) not started.

**Decision (review):** 2026-12-06: scope kept small: no Mason packages or treesitter parsers (lazy.nvim and Mason do that on
first start), no Nerd Font, WSL, Docker or AI tools (manual, per install.md). The Linux script does not install Neovim
0.11+ when the distro's is older; it says so. Package names for dnf, pacman and Termux are inferred, as in `dependencies.md`.

- 2026-12-15: dry-run verified in a clean worktree of `PR-release26-cleanup`
  (`../nvim.ws/task-116`, branch `PR-task-116`, commit `d930624`), clean before and
  after:
  - `pwsh -NoProfile -File bootstrap.ps1 -WhatIf` -> exit 0, printed
    `What if: Performing the operation "winget install" on target "LLVM.LLVM".`;
    the other base tools (nvim, git, curl, rg, fd, make, node, python, pwsh) are
    on PATH and were skipped.
  - `sh bootstrap.sh --dry-run` in WSL `alma` and `weasel-ddev` (dnf) -> exit 0,
    printed `would neovim`, `would ripgrep`, `would fd-find`, `would nodejs`;
    git, curl, make, gcc and python are on PATH and were skipped.
  - from Windows Git Bash `sh bootstrap.sh --dry-run` -> exit 1,
    `missing a package manager (apt, dnf, pacman, pkg)`: the `.sh` targets
    Linux/Termux; `bootstrap.ps1` is the Windows script. No script fault found,
    no code change.

## Verify

Hands-on checks, kept apart from the build steps.

- [x] `bootstrap.ps1 -WhatIf` and `bootstrap.sh --dry-run` list what you expect
- [ ] on a clean Windows VM and an isolated `NVIM_APPNAME` profile (change tasks 2.1, 2.2)

## Original notes

```markdown
- What worries me (manus im)
  - The main problem is maturity, not taste.
  - The GitHub repository appears to have been created on November 7, 2026, has zero stars, zero forks, no releases, no
    license listed, and its default branch is unusually named enterprise. Its latest commits are effectively the initial
    author’s ongoing development work. Repository metadata
  - The dependency surface is also large. A serious installation may involve Neovim 0.11+, Git, curl, ripgrep, fd, Node,
    Python, PowerShell 7, GNU Make, Go, PHP, a C compiler, Nerd Fonts, WSL, Docker, and several optional AI tools. That
    is perfectly reasonable for the author’s Windows workstation, but it is not a portable “clone this and forget it”
    distro.
  - install all deps automagically
    - [ ] write a bootstrap.sh
    - [ ] write a bootstrap.ps1
  - manual testink
    - [ ] test on a real lumix
    - [ ] test on a termux
    - [ ] test on a vps / free shell
    - [ ] try it in an isolated NVIM_APPNAME profile

  - [ ] set up github actiones para tests
    - [ ] do a install-and-enable everything test
    - [ ] add some ci bling to the readme
```

From `legacy/nvim-config/todo-2026.md`.
