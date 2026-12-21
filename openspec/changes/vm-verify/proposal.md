# vm-verify: a clean machine for real-UI verification

Tags: testing, verification, vm, harness, windows
Status: Proposed, review in Q1 2027 (nothing to build now)
Milestone: Q1 2027
Milestone-Id: m-3
Task: TASK-426
Related: `ops-interactive-own-session` (m-4, Q3 2027), `verify-agent-work`, `process-diet`,
`ops-test-interactive-prove-behavior`
Background: `../process-diet/background.md`; `doc-wip/readme.2026-12-21.nvimos-lean-first-officer-vm.md`;
why the meta repo exists: `backlog/docs/meta-purpose.md`

## Why

Real-window tests cannot run on hosted Windows runners (no interactive desktop) and should not run
on the user's desktop (interrupts, keys can land in the editor). `ops-interactive-own-session` lists
the options for a second session on this machine and is planned for Q3 2027. A golden VM with
snapshot/restore gives real, user-like verification with no state leak and without touching the
user's desktop, and can later serve any repo.

## What

- A separate, provider-agnostic tool/interface (`verify-runner`). first-officer's verify step calls
  it via config (`environment = "vm-win11"`); ops/make can call it directly too.
- Minimal CLI contract:

```
verify-runner run --image win11-base --repo <path> --commit <sha> \
  --command "make test-interactive" --artifacts out/ --timeout 15m
```

- Runner responsibilities:
  - Golden image + snapshot/restore per run (cheap reset, revert always).
  - Auto-login interactive session; test driver runs in that session (a service cannot drive UI).
  - WinRM/SSH only for copying artifacts and starting the in-session task.
  - Copy build + tests in, run with timeout, collect result JSON, screenshots, logs; revert.
- Backends behind one interface, not baked in: local QEMU or Hyper-V, a second physical machine over
  SSH, later cloud. A second machine on the LAN is enough for the first cut.
- Keep the fast headless verify layer local; VM only for keyboard/focus/window cases.

## First cut

- One golden Windows image + a small wrapper that resets, copies, runs and fetches artifacts; prove
  one scripted interactive test end-to-end, then generalize.
- Open questions: VM host machine and hypervisor; Windows edition/licensing; artifact return path;
  whether the Mac runner pattern (`make mac-test`) is the shape to reuse.

## Acceptance to review

- `verify-runner` runs from the CLI against the golden image and returns a report without touching
  the user's desktop.
- A rerun reverts state; a failed run still leaves artifacts.
- first-officer can invoke it as its verify step through config.
