# Tasks

Proposal: `ops-test-interactive-prove-behavior`.

Decided by the user, 2026-12-07: building may start while the proposal is a draft, as `PR-*`
branches; the documents are gone over before the proposal is finished.

## 1. Build

- [ ] 1.1 Document measured timings (startup vs case bodies) in `tool/interactive/README.md`
- [ ] 1.2 Command file protocol: runner writes `{op,id}`, probe acks via status `seq` / `done`
- [ ] 1.3 Implement `reset` in-app (clear nav, dismiss overlays, known mode+focus, same folder)
- [ ] 1.4 `run.ps1` calls reset before each case; keep single process; keep 20 s case timeout
- [ ] 1.5 Expand status fields only as cases need them (e.g. filter text) — no screenshots
- [ ] 1.6 Optional later: `ext.ops.interactive` VM service; Mac key sender; mouse tokens

## 2. Verify

- [ ] 2.1 Two cases in one run: second case still passes after first leaves a non-default mode
- [ ] 2.2 `interactive_timeout=1` still fails a long case
- [ ] 2.3 With `OPS_INTERACTIVE` unset, probe is inert (`make live` / release unchanged)
- [ ] 2.4 No PNG / agent-vision step in the oracle path
