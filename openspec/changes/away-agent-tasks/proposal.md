# Away Team: resumable agent tasks and `away contract`

Tags: away, go, cli, agents, make
Status: Approved, 2026-12-13
Builds on: `away-team`
Code: `ws/nvimos-away-team`

## Why

A project often has tasks left over that an agent could work through while I am away. I want to
schedule that the same way I schedule any long make job: the agent starts in the project, resumes
the remaining work, exits when it stops, and `away` learns how much is left. Claude, Vibe and Grok
should all be able to take that seat.

`away` already runs make targets and reads a `remaining work = yes|no [count=N]` line. What is
missing is an agreed pair of target names, and a way to get a working template.

## Use

In a project, I run `away contract`, copy what it prints into the Makefile and the two text files,
write my tasks as checkboxes, and run `away add away-resume agent=grok`. Later, `away list` shows the
remaining count and `away logs <id>` shows what the agent reported.

## The contract

A resumable project defines two targets:

- `away-resume`: one work session. It does some of the remaining work, exits, and ends by calling
  `away-remaining` in a fresh sub-make.
- `away-remaining`: cheap, changes nothing, prints `remaining work = yes|no [count=N]`.

When the job target is `away-resume`, `add` rejects the job if `away-remaining` is missing, and
seeds the count from it. Other targets keep today's behaviour (seeding from `remaining`).

The agent is an ordinary make variable (`agent=claude|vibe|grok`), so `away` knows nothing about
agents.

## `away contract`

Prints the template to stdout. It writes no files. The output has three labelled parts, with
comments saying what is required and what is only an example.

Makefile:

```make
# required by away: away-resume, away-remaining
# away runs these from sh, also when the rest of the Makefile uses pwsh
away-resume away-remaining: SHELL := sh
away-resume away-remaining: .SHELLFLAGS := -c

# optional: which agent does the work (away add away-resume agent=grok)
agent ?= claude
prompt = $$(cat away-prompt.md)

cmd_claude = claude -p "$(prompt)" --permission-mode acceptEdits
cmd_vibe   = vibe -p "$(prompt)" --trust --agent accept-edits
cmd_grok   = grok -p "$(prompt)" --permission-mode acceptEdits

away-resume: ## one agent work session
	@($(cmd_$(agent)) || true)  # agent exit never fails the session
	@$(MAKE) -s away-remaining

away-remaining: ## unfinished tasks, as away reads them
	@test -f away-tasks.md || exit 1; \
	 n=$$(grep -c '^- \[ \]' away-tasks.md); \
	 if [ "$$n" -gt 0 ]; then echo "remaining work = yes [count=$$n]"; \
	 else echo "remaining work = no [count=0]"; fi
```

`away-prompt.md`:

```markdown
Resume the unfinished tasks in away-tasks.md.
First check for half-done changes: an earlier session may have been stopped mid-edit.
Do one task at a time. Test it, commit it, then tick it off.
If a task needs my decision, write the question under it and go on to the next.
Never push. End with a short report: done, not done, why.
```

Who updates `away-tasks.md` (division of labour): the **owner or PM adds**
tasks (checkbox lines); the **resume agent is the only one who ticks** a box
off, after the task is tested and committed — that tick is also what makes
`away-remaining` report progress to away. The agent must never delete or
rewrite other boxes.

`away-tasks.md`, the example task:

```markdown
- [ ] Add a --version flag
  Done when: `mytool --version` prints the version and a test covers it.
```

A missing task file is an error, not "no work left".

## Next task: resumable-agent parameters (owner, 2026-12-13)

Away delegates the choice of agent to the Makefile, but it also delegates
everything about HOW the agent runs — which model, how much effort, how long
it may run. That should be parameters, not hidden in the recipe:

- `away-resume` gains make variables with defaults, e.g. `model ?= default`,
  `effort ?= default`, `max-runtime ?= 45m` (names to settle in the lane).
- The variables reach the agent in two places: the recipe (so `cmd_claude` /
  `cmd_vibe` / `cmd_grok` can map model/effort onto their own flags), and the
  prompt (so the agent itself is aware: "you are <model>, budget at most
  <max-runtime>, effort <effort>; wrap up before the limit").
- Maximum runtime binds the agent visibly to away: the template passes it
  through as away's own `--timeout` on the job (`away add away-resume
  timeout=45m`), so the bare-invocation one-liner carries it too. The
  job's stored timeout overrides the global 45-minute default (OP ruling
  2026-12-14, D57) on every start. One source of truth, not two competing
  limits.
- away stays agent-agnostic: it never interprets model/effort; it is all
  Makefile + prompt.

## Not in this version

- Tasks that are not make targets.
- Agent support inside `away` (choosing models, parsing reports).

## Decisions (PM review, 2026-12-13)

- Bare invocation does NOT default to `away-resume`. Instead (revised
  2026-12-13, owner): bare `away` with no arguments is context-aware. When the
  current directory has NO compatible make targets, it prints a one-line
  description of what away is, then compressed usage covering only scheduling
  (`away add <dir> <target> [VAR=value ...]`) and listing (`away list [-v]`);
  full help stays at `-h`. When the current directory DOES have compatible
  targets, it lists them (the same target check admission uses) and prints —
  without running anything — a one-liner that would schedule each, e.g.
  `away add <target>` (folder implied). Compatible targets are printed as commands, never
  scheduled. (Lane R1.)
- One `away-resume` job per folder: `away add` refuses a second active
  `away-resume` for the same dir (cheap guard, lane R2).
- The agent's exit code is NOT allowed to fail the session: the template runs
  the agent with `|| true` so a time/turn limit or refusal cannot mark the job
  failed; `away-remaining` decides progress, and the D38 stall guard catches a
  cleanly-exiting agent that does no work.
- Checkbox counting expects `^- \[ \]` at column 0; nested/indented boxes
  are not counted (documented in the template comment).

## To verify

- The template has not been run. In particular: `sh` is found under `away`'s environment, and
  target-specific `SHELL` works under a pwsh Makefile.
- What each agent refuses in headless mode without a person to approve (tests, `git commit`).

## Delivery (approved plan, 2026-12-13)

Broken up between agents the usual way: one builder per lane on its own
worktree/branch, fresh-context reviewer, fixer for findings, PM verifies and
merges --no-ff. Prompts, final messages and verdicts land in .prompts/.
The repo-side contract (Makefile targets, away-tasks.md, away-prompt.md) is
already in place on main (e33a4bc); the lanes below cover the away-code work.

- Lane R1 (builder): `away contract` command — prints the three labelled
  template parts (Makefile, away-prompt.md, away-tasks.md) with
  required-vs-example comments; writes no files; help text; tests pin the
  template bytes.
- Lane R2 (builder): add-side seeding for the resume contract — when the
  target is `away-resume`, require a literal `away-remaining:` rule and seed
  the count from it (generalizes D37); spec section 3/4 wording as a PM
  amendment request. Tests: missing away-remaining rejects, count seeded,
  other targets unchanged.
- Reviewer: one fresh-context review covering both lanes (paths disjoint,
  reviewed together on the merge-base).
- Fixer: findings only, then PM merge.

## Review reconciliation (fresh-context agent review + PM, 2026-12-13)

Agreed, to implement with the lanes:
- Template guards: a typo'd `agent=` (empty `cmd_` expansion) errors loudly
  instead of silently doing nothing; the template comment states
  `away-prompt.md` is required (P3/P4).
- Template comment: both contract targets must exist before
  `away add away-resume` succeeds (bare-invocation one-liner may name it
  before the contract is complete) (P6).
- CRLF fixture test for the checkbox count (Windows `core.autocrlf=true` is
  the normal case) (P5).

OPEN-DISAGREEMENT (not blocking; owner rules later):
- Add-time seeding failure: reviewer wants a failed/errored
  `away-remaining` at add time to REJECT the job (stderr as reason). The PM
  keeps D37's precedent as implemented on PR-r2: timeout/failure/nonzero =
  count-less, never a rejection — a broken counter should not block
  scheduling the work; the run itself fails loudly. Both positions stated;
  owner call.
- Max-runtime single source of truth: **ruled (OP, 2026-12-14)** — the
  template passes `timeout=` through at add time; the job stores it and
  uses it on every start, overriding the global 45-minute default
  (D57). The bare-invocation one-liner carries the per-task timeout.
