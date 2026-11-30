# Design

Written 2026-11-28 by a background agent, from the config's `tests/` and its specs; nothing was
run. `(inferred)` marks a reading or an assumption, as in `dependencies.md`.

## CI plan

A plan for the GitHub Actions workflow of TASK-117 (`.github/workflows/` in the config repo,
`nvimos/onscreen`); no workflow file is written yet. What each job installs comes from
`dependencies.md`.

### Jobs

1. Clean clone, headless load
   - Check out the repo into an isolated profile: `NVIM_APPNAME=onscreen-ci`, so the config lives in
     `~/.config/onscreen-ci` (Linux) or `%LOCALAPPDATA%\onscreen-ci` (Windows) and the data in its
     own folder; nothing touches a real `nvim` profile
   - Install only the base tools: nvim, git, curl, rg, fd, a C compiler, the tree-sitter CLI
   - `nvim --headless "+Lazy! restore" +qa` (versions from `lazy-lock.json`), then
     `nvim --headless -c "lua print(pcall(require,'lazy'))" -c q` and a start that fails on any
     error message; the plug-wip plugins come from GitHub (tox2ik/*), as in a fresh clone
   - Pass: exit 0, no `E` messages, `:checkhealth` written as an artifact (inferred: read it, don't
     fail on it, until the warnings are known)
   - Runs `tests/` `D=startup` (the clean-clone case already copies `git ls-files` into a temp
     `XDG_CONFIG_HOME`); the 1 s startup limit is for a working machine: report the time, don't fail
     on it on shared runners (inferred)
2. Install and enable everything
   - The job writes `lua/genja/lsp/local.lua` with every language in `enabled` set to true
   - Installs every executable of `dependencies.md`: Node, Python, Go, pwsh, make, PHP (Linux only),
     composer, cmake (inferred list)
   - `nvim --headless "+Lazy! sync" "+MasonToolsInstallSync" +qa` installs servers, tools and
     linters (`lua/lazyp/langs-comps/mason-tool-installer.lua`); the scheduled parser install runs
     with the start, so wait for it or call it with `:wait()` (inferred)
   - `make status` in `tests/`: every on row must be ok; the table is an artifact
3. Tests without secrets
   - `make test` in `tests/`, by dir, with the groups that need no account, key or local server:
     `completion`, `comps011` (groups `mason`, `lsp`, `ready`, `cmp`, `lint`; `warmup` needs Go and
     is slow), `claudefterm` (it uses `fake_claude.cmd` / `fake_claude.sh`), `f2`, `map-plugin`,
     `md`, `messages`, `reload`, `telescope-keymaps`, `ui`, `unsaved`, `startup`
   - `G=gather` on a schedule (nightly), the default run (slow ones left out) on every push
   - `failed.json` and `timings.json` as artifacts; the timings say how fast a runner is, not the
     config (inferred)
   - The README badge shows this job

### Matrix

| OS             | Neovim          | Jobs    | Notes                                                       |
|----------------|-----------------|---------|-------------------------------------------------------------|
| windows-latest | stable, nightly | 1, 2, 3 | the main platform; tests run as written (`pwsh.exe`)        |
| ubuntu-latest  | stable, nightly | 1, 2, 3 | `tests/Makefile` needs `pwsh` instead of `pwsh.exe`; PHP and phpactor native |
| macos-latest   | stable          | 1       | optional; not a target platform (inferred)                  |

- Stable is 0.11 or 0.12: nvim-treesitter `main` wants 0.12+ (see `dependencies.md`); on 0.11 job 1
  shows whether that holds
- Nightly allowed to fail, so a Neovim regression doesn't block a push (inferred)
- Cache the lazy, mason and parser folders, keyed by OS, Neovim version and `lazy-lock.json`; a
  cache miss is the real clean install (inferred)
- `GITHUB_TOKEN` in the env for Mason's GitHub release downloads, against rate limits (inferred)

### What can't run in CI

- `tests/llm` (minuet ghost text): needs a model server or an API key
- The ask, commit and claudefterm backends with a real claude, gemini, copilot, aichat or ollama:
  accounts and tokens; only the fake claude runs
- codecompanion over ACP: Claude Code with `CLAUDE_CODE_OAUTH_TOKEN`
- Everything that needs WSL on Windows: phpactor (the Windows path of `lang/php.lua`), ansible-lint,
  DDEV and Xdebug; GitHub's Windows runners have no ready WSL distro (inferred). On Linux phpactor
  runs from Mason, so PHP is tested there
- Docker tasks on Windows (Windows runners run Windows containers only) (inferred)
- Termux, a real Linux laptop (TASK-82) and a VPS (TASK-86): manual
- Anything visual: Nerd Font icons, colours (`hilite.lua` contrast is measured headless, so a test
  could do it), nvim-qt, Neovide, the right-click menu
- Startup time against the 1 s goal: shared runners are noisy; measure, don't gate
- es.exe (Everything): a service with an index; live find falls back to fd
- The startup profiling targets (`Makefile.startup.mk`, `tests/startup/jitprof.lua`,
  `report.lua`): they build paths from `LOCALAPPDATA/nvim`, so they don't follow `NVIM_APPNAME` or
  Linux
