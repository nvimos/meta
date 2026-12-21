# Lean nvimos: first-officer, away as runner, and a VM verify workflow

## Verdict

The direction is right: the value is drifting into process, and the useful products to converge on are first-officer (harness: specs -> build -> verify -> records) and a clean verify runner (a separate machine or VM for real-UI proofs). Making the tools repo-agnostic is also right.

Three corrections:

## 1. Keep the seam: first-officer is the harness, away is the runner

The `agent-harness` proposal already got this right; do not merge them.
- away stays generic: schedule, idle check, timeout, logs, stop, crash recovery. It knows nothing of roles, models, or steps.
- first-officer owns task/spec input, context composition, fixed steps (build, review, fix, verify), iteration signal, records, roster. It submits to away (or any runner) through a thin interface.

Pulling away's "pros" into first-officer means using away better, not absorbing its scheduling code. Otherwise there are two state machines for the same iteration (the proposal already warns about away's tick-and-reprobe). One owner for iteration state: first-officer.

## 2. Repo-agnostic means a small config file, not a framework

A minimal per-repo config (`.first-officer.toml` or `first-officer.toml` with sane defaults):

```toml
[task]
source = "tasks/"              # or a single .md, optional
rules = ["AGENTS.md"]          # short, repo-local context

[steps.build]
command = "make build"
[steps.review]
runner = "reviewer"            # different model family than builder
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

What this does for bloat:
- Kills the need for giant rule files for harness work: rules become short repo-local files referenced by config; the harness injects them per role. No hand-written `.prompts/` files; the harness writes records.
- Replaces the OpenSpec+Backlog dependency with "a task/spec file works; OpenSpec/Backlog are optional sources". Ops can still read them; first-officer should not require them.
- Keeps the good parts of the process: review by a different model, iteration by explicit signal, record completeness, stop on failed tests, no auto-loops. Drops the ceremony: proposals only when a decision is genuinely hard; otherwise task -> build -> verify -> done.
- Ops stays a front-end, not the owner: "New task from Ops" writes a task file and asks first-officer to run. No orchestration logic in the Flutter app.

Sequence: build a thin vertical slice in first-officer — `init` (writes config template), `run <task>` (build + review + fix + verify once), `status` — and prove it on one small repo before touching ops or meta. Only then add the second runner.

## 3. The VM verification layer is the right next big piece; define it as its own contract

Real-UI tests are the gap the culture cannot close on the user's desktop: hosted Windows runners have no interactive desktop, and the user's machine cannot be taken over. A VM is the correct answer, and it should be a separate tool/interface so first-officer and ops do not each invent one.

Minimal contract, independent of the harness:

```
verify-runner run --image win11-base --repo <path> --commit <sha> \
  --command "make test-interactive" --artifacts out/ --timeout 15m
```

Runner responsibilities:
- Golden image + snapshot/restore per run (no state leak, cheap reset, revert always).
- Auto-login interactive user session + test driver running in that session (a service cannot drive the UI). WinRM/SSH only for copying artifacts and starting the in-session task.
- Copy build + test scripts in, run with a timeout, collect results JSON, screenshots, logs, then revert snapshot.
- One interface later backed by local QEMU (Linux host), Hyper-V, a second physical machine over SSH, or cloud. Do not bake in the provider.
- Practical first cut: a golden Windows VM on a second machine or the Linux host plus a small wrapper that can reset, copy, run, and fetch artifacts. Prove one scripted interactive test end-to-end before generalizing. Keep the safe headless verify cases as the fast layer; VM only for what truly needs a window.

## Risks

- Do not rebuild the planning forest inside first-officer. One-page spec + config schema, then code.
- Success metric first (as in `verify-agent-work`): "point at a repo, define one task, walk away, come back to a built change with a verify report" — count completion rate and user minutes spent. If the harness does not beat hand-prompting on that, it is not lean yet.
- Failure semantics stay as rigorous as away: rejected signal while running, stale claim -> failed-abandoned, unknown state fails closed, caps stop the user from signaling forever. Keep that; do not simplify it into autopilot loops.
- Keep ops/relay/away as working projects: the harness should make their verification cheaper, not become a new central project everything waits on. First-officer is a means; a useful repo-agnostic build-and-verify runner is the end.
