# Tasks

## 1. Build

- [ ] 1.1 freeze `internal/job` and the shared interfaces (`Store`, `Runner`, `ProbeRunner`,
      `PowerChecker`, `Scheduler`, `InputWatcher`, `Clock`)
- [ ] 1.2 foundation: path normalization (Windows/UNC/MSYS), Makefile variable scan, `jobs.json`
      store with atomic writes, locks and id hashing
- [ ] 1.3 execution: probe runner (5m cap, progress markers, status-line parse), real runner
      (`--max-run`), process-tree kill, probe file-snapshot guard
- [ ] 1.4 CLI: subcommand detection, `add` admission pipeline, `list`/`status`, duration and
      `cancel -i` parsers, `resume`, `prune`, `cancel <id>` / `cancel <dir> <target>`
- [ ] 1.5 scheduler: `tick-all` loop and state transitions, `away-tick` task creation via XML,
      `enable`/`disable`, `status` from task XML
- [ ] 1.6 power/input: battery decision table, sleep query and warning, wake lock during runs,
      keyboard/mouse hooks with injected filtering, activity-run grace, `ui.lock`
- [ ] 1.7 logging and observability: event log with rotation, `tick start/end`, decision context
      (battery, idle, sleep), per-run capped output

## 2. Verify

Owner-gated; nothing in section 12 of the spec runs without an explicit go-ahead.

- [ ] 2.1 injected flag, keyboard: SendInput / SendEvent / SendPlay against the hook
- [ ] 2.2 injected flag, mouse: same, `LLMHF_INJECTED`
- [ ] 2.3 hook interaction: AHK SendInput while the hook is installed
- [ ] 2.4 probe contract: dummy Makefile with yes / no / missing line / slow branches
- [ ] 2.5 process kill: target spawns a sleeping child; cap and stop both kill the tree
- [ ] 2.6 activity grace: under 5 minutes does not stop, over 5 minutes stops
- [ ] 2.7 battery thresholds at 29/30/31/32 percent through the abstracted interface
- [ ] 2.8 scheduling: `enable` writes both triggers and the settings; `disable`; `status` reports
- [ ] 2.9 cancel interaction: `1 2 3 4`, `1,2,3,4`, `1-4`, `2,3 10-20 40 50`, reversed `20-10`,
      `-t 5s`
- [ ] 2.10 crash recovery: kill a tick mid-run; the next tick clears the run marker, no orphan
- [ ] 2.11 corrupt store: restore from `.bak`, quarantine the bad file, keep the CLI usable
