# Agent workflow: from written rules to mechanisms

Tags: ops, workflow, agents, verify
Status: Proposed (2026-12-10). Part 2 (results per branch) built the same day; the rest waits.
Backlog: TASK-311. Source: the workflow review of 2026-12-10 (`nvimos-ops/doc-wip/readme.2026-12-10.workflow-review.md`).

## Why

Two months of work with agents on Ops built the right habits: a written spec, dated decisions, measured
performance gates, verification from the user's seat. What slows the work down is that much of it lives
in prose the agents must remember (about 700 lines of CLAUDE.md read on every turn), and in files that
every branch edits. On 2026-12-10 that showed as an agent calling a Mac that no longer exists, a README
that grew to 220 KB of garbled characters over six merges unnoticed, and eleven branches that all
conflicted in the same two files. Each problem had a rule; none had a mechanism.

The many branches were a deliberate stress test of the app's branch and merge views (the user,
2026-12-10), and they did their job; the lesson is about the files they shared, and about how many to
keep open outside such a test.

## The improvements, and how each shows up

### 1. Hooks for the "never" rules

Today: CLAUDE.md says never start `make live`, `run`, `test-interactive`, `shots-live`, `snappy-app`,
`show-files` or `pdf-check` on your own; never `dart format` a whole file; never run `mac-*`; never
commit `pubspec.lock` or `generated_plugin*` from a worktree; never push without asking.

Then: a `PreToolUse` hook in `.claude/settings.json` (a small PowerShell script in `tool/hooks/`) reads
the command an agent is about to run and refuses the listed ones with a one-line reason, unless the
user has set `OPS_ALLOW_WINDOW=1` (the trials, a run the user asked for). What the user sees: an agent
that tries `make live` gets "refused: make live opens a window; the user starts it" and goes on; the
rule disappears from CLAUDE.md, replaced by one line pointing at the hook.

### 2. Results per branch or agent (built 2026-12-10)

Today (before): every verify run wrote `results/verify/report-<n>.md`, `result-<commit>-<n>.json` and
screenshots into one folder, numbered per folder; two branches made the same `report-7.md` and every
merge conflicted.

Then: `tool/interactive/run.ps1` writes into `results/verify/<tag>/`, where `<tag>` is the branch
without `PR-`, or `$env:VERIFY_TAG`, or `-Tag <name>` (an agent's name, a task id). A branch only adds
files in its own folder, so its results merge cleanly. The files directly under `results/verify/` stay
as the record of the runs before.

Next step, same idea: the case table in `tool/interactive/README.md` (the other file every verify
branch edited) is generated from the cases themselves (each declares its task and box), by a small
script, and a test fails when the table is out of date. A new case then touches only its own file.

### 3. A guard for size and garbled text

Today: nothing noticed a README doubling on every merge (8 KB to 220 KB, a curly apostrophe re-encoded
as code page 437 each time).

Then: a check (`tool/check_text.ps1`) run by CI and by a `pre-commit` hook fails on a tracked text file
over 100 KB that is not on an allow list (the snappy fixtures are), and on mojibake sequences (`├`,
`Ôö`, `ÔÇ`) outside the files that draw boxes on purpose (`plan-md/window.md`, the workflows). What the
user sees: the commit that garbles a file is refused, with the file and line.

### 4. The agents can read the budget

Today (built 2026-12-10): the status line writes the 5-hour and weekly percentages to
`~/.claude/usage-latest.json`.

Then: long work (trial rounds, forks, second models) reads it between rounds and stops at the limit the
user named; a hook refuses to start a new fork above it. What the user sees: "stopping: weekly use 83%,
the limit you set" instead of a surprise.

### 5. A desktop of its own for the window checks

Today: the verify cases take the user's screen and keyboard, so they run in batches when the user
steps away, and an agent may not start them.

Then: proposal `ops-interactive-own-session` goes first: a second Windows session (or a VM with
auto-logon as a self-hosted runner) where the cases run on every merge to `main`. What the user sees:
the "Needs Test" queue drains by itself; a window check failing shows on the commit, like a unit test.

### 6. CLAUDE.md trimmed to what every turn needs

Today: one file of about 700 lines: rules, histories, build notes, the Mac.

Then: the root file keeps the rules every turn needs (tests, commits, the window rule, UI rules), under
about 200 lines. Histories (the performance bugs, the flaky test lists) move to `doc/` with a pointer;
build notes move next to their tools (`tool/README.md`, `tool/interactive/CLAUDE.md`, which Claude
Code reads only when it works in that folder); "For future Flutter projects" becomes a skill. Each rule
that names a machine or a session gets a date to be reviewed. What the user sees: shorter agent
startups and fewer stale instructions; the same answers.

### 7. Per-commit chores done by a tool

Today: the hash line and trailers, the attribution line and the output format are remembered by each
agent, and the attribution rules disagree across memory, a skill and the system reminder.

Then: a `prepare-commit-msg` hook adds the `#TASK-n #proposal` line and the trailers from
`$env:OPS_TASK` / `$env:OPS_PROPOSAL` (or the branch's task); one attribution rule in one place. What
the user sees: the same commit messages, with no corrections needed.

### 8. Few branches at a time, outside stress tests

Today: up to eleven agent branches open, some stacked five deep, two pairs doing the same task.

Then: outside a deliberate stress test, at most three open agent branches, merged or dropped within a
day; a bake-off between two models ends in the same session with a verdict and one branch deleted.
This is a working agreement, not a mechanism; History's Unmerged map shows when it is broken.

### 9. An MCP to the app itself

Today: the agents see the running app through a status file the probe writes (`interactiveSnapshot`,
its version bumped three times this week, with a merge conflict over the number) and through
screenshots.

Then, in two steps: first try the Dart and Flutter MCP server (`dart mcp-server`) in a `make live`
session (runtime errors, widget tree, hot reload for the agent); then, if it helps, a read-only MCP
endpoint in Ops (shown mode, selection, open dialog, last notice, the merge view's chunks) that
OpenCode, Vibe and Claude all use, in place of the file protocol. What the user sees: agents that
debug the live app without screenshots.

## Order

2 (done, then the generated table), 3, 1, 4, 6, 7, 5, 9; 8 applies from now.

## Open questions

- Hooks: block outright, or ask the user (Claude Code's hook can answer "ask")?
- The CLAUDE.md trim: which histories the user still wants in front of every agent.
- The own-session desktop: a second user session on this machine, or a VM.
