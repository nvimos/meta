# Tasks

Proposal: `ops-maintainability`. Backlog: TASK-269 … TASK-278.

## 1. Build

- [x] 1.1 **TASK-269 guardrails:** list the giant files and the "sibling file, not more lines"
  rule in `CLAUDE.md`; audit `catch (_)` in `lib/` and fix only cases that hide a failed
  load/action; give each open `bugs.md` item a Status line — `983f336` on `PR-maintain-guardrails`
- [x] 1.2 **TASK-270 key drift:** test (and optional `make key-drift`) comparing Help `keyTable`
  chords to PLAN `### Keys`, with an explicit alias map; fails on one-sided chords —
  `4e11525` on `PR-maintain-key-drift`
- [x] 1.3 **TASK-271 parity:** add high-traffic cases to `local_backend_parity_test` (status, one
  diff path, stage/unstage file, ignore read, planning paths) — `a8a8630` on `PR-maintain-backend-parity`
- [x] 1.4 **TASK-272 flaky hygiene:** archive rename Access-denied (retry-safe or isolated) and
  `status_store_test` two-mode case — `0922e38` on `PR-maintain-flaky-tests` (rename retry fix;
  status_store timeout+retry quarantine)
- [x] 1.5 **TASK-273** extract `add_ignore_view.dart` widgets into `lib/ui/add_ignore/`; page +
  keys stay; tests unchanged in intent — `375014d` on `PR-maintain-split-add-ignore`
- [x] 1.6 **TASK-274** extract `changes_view.dart` into `lib/ui/changes/` the same way —
  `d7b8f55` on `PR-maintain-split-changes-view`
- [x] 1.7 **TASK-275** split `Workspace` internals behind the same public `ChangeNotifier` —
  `b82790b` on `PR-maintain-split-workspace`
- [x] 1.8 **TASK-276** split `LocalBackend` by domain (`lib/local/…` delegates); public class stays —
  `cdee9a9` on `PR-maintain-split-local-backend`
- [x] 1.9 **TASK-277** split `ChangesState` (diff cache / actions / pane motion) and thin `shell.dart` —
  `2d083b8` on `PR-maintain-split-changes-state-shell`
- [x] 1.10 **TASK-278** focus restore helper; Escape after Shift+P/C; Directories `gi`; short
  pane-nav note — `a34d844` on `PR-maintain-focus-pane`

## 2. Verify

- [ ] 2.1 after each extract: `make analyze` and that mode's test files green on Windows
- [ ] 2.2 `make key-drift` red when a PLAN chord is removed from Help (temporary edit in a worktree)
- [ ] 2.3 `make test-parity`: new cases fail if LocalBackend and NvimBackend disagree on the fixture
- [ ] 2.4 flaky targets: 10 local runs of the fixed file without a spurious fail, or documented
  quarantine; covered again by `make test-maintain` (archive_fallback + status_store)
- [x] 2.5 Escape / `gi`: `make test-focus`; Escape focus also checked in the running app
  - checked 2026-12-09: `make test-focus` 32 passed (Ops `c424b4d`); `make test-interactive` on
    `0a91b03` passed `escape-alt-bracket` (Shift+C) and `dirs-gi`; Shift+P by a widget test only
- [ ] 2.6 hands-on: open Add and Ignore and Changes after their splits; keys, side pane, stage,
  and commit still feel the same
- [ ] 2.7 after merging maintain PRs: `make verify-maintain` then `make test-widgets` (and
  `make test-interactive` for live focus) on the integration tree (claude27: not computer-use)

## 3. After release26

- [ ] 3.1 once release26 is pushed and its release is built: remove `make test-maintain`,
  `make verify-maintain` and the `maintain_tests` list from the Ops Makefile (kept until then, for
  the compression and optimization still to come)
