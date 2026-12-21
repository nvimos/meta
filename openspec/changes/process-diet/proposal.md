# process-diet: lean, repo-agnostic first-officer with away as a pure runner

Tags: harness, agents, process, away, first-officer
Status: Proposed, review in Q1 2027 (nothing to build now)
Milestone: Q1 2027
Milestone-Id: m-3
Task: TASK-425
Related: `agent-harness` (TASK-319), `harness-state-machine`, `agentic-planning`, `verify-agent-work`
Background: `background.md` in this folder; full note in `doc-wip/readme.2026-12-21.nvimos-lean-first-officer-vm.md`;
why the meta repo exists: `backlog/docs/meta-purpose.md`

## Why

The workflow is becoming heavier than the work: hundreds of proposals, very large rule files,
dozens of narrow make targets, hand-written prompts and hand-written records, and verification
waiting on the user. The useful core should be two tools:

- `first-officer` (the harness): spec -> build -> review -> fix -> verify -> records.
- a clean verify runner (separate change: `vm-verify`).

Both should work on any repo, not only on ops/relay/meta. Keep the parts of the process that pay
off (reviewer is a different model family, iteration by explicit signal, record completeness, stop
on failed tests, verify gate, fail-closed state) and drop ceremony that does not.

## What

- **Seam stays:** first-officer owns orchestration (task/spec input, context composition, steps,
  iteration state, records, roster). away stays a generic runner: schedule, idle, timeout, logs,
  stop, crash recovery; it knows nothing of roles, models, or steps. One owner for iteration state.
- **Repo-agnostic config file** per repo (name TBD, e.g. `.first-officer.toml`), with sane
  defaults when a repo has none:

```toml
[task]
source = "tasks/"              # or a single .md, optional
rules = ["AGENTS.md"]          # short, repo-local context

[steps.build]
command = "make build"
[steps.review]
runner = "reviewer"
[steps.fix]
command = "make test"
[steps.verify]
command = "make test-interactive"
environment = "vm-win11"       # or local, optional

[limits]
max_iterations = 3
per_run_cap = "45m"

[artifacts]
out = "results/verify/"
```

- **Task/spec input is a file.** OpenSpec/Backlog stay optional sources; no dependency on the
  planning repo. Ops may keep reading them.
- **Rules live in the harness config, not scattered** in CLAUDE.md, away-prompt.md and make targets
  (matches the direction on TASK-392). Short repo-local rule files are referenced by config.
- **Harness writes its own records** (prompt, answer, verdict, per step); no hand-written `.prompts/`.
- **Ops is an optional front-end:** it composes a task, asks first-officer to run, shows status/logs.
  No orchestration logic in Flutter.
- **Thin vertical slice first:** `init` (config template), `run <task>` (build + review + fix +
  verify once), `status`; prove on one small unrelated repo before ops or meta integration.
- **Ceremony threshold:** proposals only when a decision is genuinely hard; otherwise task -> build
  -> verify -> done. No new mandatory docs.

## Open questions

- Config file name/format and default steps for repos with no config.
- How much of `agent-harness` (signal/DRY/claims/caps) moves here vs stays there; avoid duplicate
  proposals.
- Where records and roster/limits live; what away reads.
- Success metric: "point at a repo, define one task, walk away, come back to a built change with a
  verify report"; count completion rate and user minutes spent. If it does not beat hand-prompting,
  it is not lean yet.

## Acceptance to review

- One repo-agnostic config drives an end-to-end run on a second, unrelated repo.
- away is used through its runner interface and is not extended with harness concepts.
- No new mandatory documentation; proposal/config/rules stay bounded.
