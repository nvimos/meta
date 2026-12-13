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

## Open questions

- PowerShell cannot source a `.sh` file. Is the separate `.ps1` in `~/.profile.d/` right?
- My bash modules live in `~/.bash_profile.d/`. Should `-i` use that when it exists?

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
