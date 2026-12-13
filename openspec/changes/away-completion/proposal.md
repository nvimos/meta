# Away Team: shell completion

Tags: away, go, cli, completion
Status: Approved, 2026-12-13
Builds on: `away-team`
Code: `ws/nvimos-away-team`

## Why

`away` has many subcommands, flags and job ids. I want to complete them in the shell I am using.

## `away completion [bash|zsh|pwsh] [-i [-y]]`

- Prints completion code for the shell it was invoked from, detected from the parent process. The
  optional argument overrides detection. If detection fails, it asks for the argument.
- Completes subcommands, their flags, job ids where one is expected, and `list` states.
- The output starts with a comment naming the `away` version that generated it.
- Without `-i` it only prints.
- With `-i` it installs into `~/.profile.d/`, asking before it creates the folder or the file, and
  before it replaces an existing file. `-y` answers yes; `-y` without `-i` is a usage error.
- File: `completion-away-team.sh` for bash and zsh, with both versions behind a shell check so that
  installing for one does not remove the other. `completion-away-team.ps1` for PowerShell.
- It does not edit profiles. After installing, it prints the line that loads the file.

## Not in this version

- Shells other than bash, zsh and pwsh.

## Decisions (PM review, 2026-12-13)

- Shell detection: environment first (`BASH_VERSION`, `ZSH_VERSION`,
  `PSModulePath`), parent-process ancestry second. When detection fails the
  command prints a usage error naming the argument; it must never prompt
  (scheduled/headless contexts have no person to ask).
- Completion of job ids reads the store strictly read-only: never create,
  lock or migrate it; absent or unreadable store means no id completions,
  silently. Reading must stay fast (<50 ms). Test-pinned.
- `-i` prefers `~/.bash_profile.d/` when it exists, else `~/.profile.d/`.
- The separate `.ps1` in the same folder is right: PowerShell cannot source a
  `.sh` file. The printed load line names the file actually written.

## Delivery (approved plan, 2026-12-13)

Broken up between agents the usual way: one builder per lane on its own
worktree/branch, fresh-context reviewer, fixer for findings, PM verifies and
merges --no-ff. Prompts, final messages and verdicts land in .prompts/.

- Lane C1 (builder): `away completion` command — shell detection from the
  parent process, generated bash/zsh/pwsh scripts (subcommands, flags, job
  ids, list states), `-i`/`-y` install flow into ~/.profile.d/ with
  confirmations, version comment header. internal/cli + tests.
- Reviewer: fresh context, different model; verdict + findings file.
- Fixer: findings only, then PM merge.

## Review reconciliation (fresh-context agent review + PM, 2026-12-13)

Agreed, to implement with the lane:
- Fix the body contradiction: detection failure NEVER prompts; it prints a
  usage error naming the argument, exit 2 (P1).
- Pin exit codes: detection failure 2; `-y` without `-i` 2; declined
  install confirmation 0 with a "not written" message (P2).
- Document explicitly: for pwsh the printed load line is the only
  integration step; creating `~/.profile.d/` from scratch is expected; no
  `$PROFILE` special case (P3).
- Pin the ancestry walk: max depth (4) and accepted process-name list
  (pwsh, powershell, bash, zsh, sh, make) so tests can pin it (P4).
