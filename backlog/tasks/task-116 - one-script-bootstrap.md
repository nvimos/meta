---
id: TASK-116
title: 'one-script bootstrap'
status: In Progress
assignee: []
created_date: '2026-11-08'
labels:
  - nvim-config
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
