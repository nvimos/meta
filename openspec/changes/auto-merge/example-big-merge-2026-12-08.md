# The big merge of 2026-12-08: plan and status board

Two working files from the merge of the ~20 `PR-*` branches into `main` (2026-12-08), kept as an
example for the agent harness work: how agents planned, rehearsed and coordinated a merge of
parallel branches. They lived only on the branch `PR-history-map` (last commit `4524f77`), which was
deleted afterwards; they describe `main` at `4c9beda`, so the "current" parts are out of date.

- Part 1, the merge plan (`merge.md`): the triage after the merge, then the plan from before it:
  inventory, merge order in phases, dry runs, notes per branch, commands, success metric
- Part 2, the status board (`coordinate.md`): right now, doing now, done / in progress / planned,
  worktree map, risks, blocker, change log

## Part 1: the merge plan (merge.md)

## Merge plan

Status: **big merge done; triage the remainder** (2026-12-08).

`main` is `4c9beda` and is in sync with `origin/main`. The old 20-branch `PR-*` set is merged
through `PR-night` (the data-loss fixes, the trim, and faster tests). What follows is now a short
triage of what is actually left, followed by the pre-merge plan kept for reference.

### Current findings

- **`main` is current and clean.** `4c9beda`, `origin/main` at the same commit. No open GitHub
  PRs.
- **All the old `PR-*` branches are merged.** `git branch --no-merged main` no longer lists
  `PR-night`, `PR-safe-*`, `PR-key-catalog`, `PR-trim`, `PR-test-speed`, `PR-git-standin`,
  `PR-interactive-reset`, or the small fixes.
- **`PR-ci-metrics` is the only real unmerged branch.** It is pushed as
  `origin/PR-ci-metrics`, clean, and based on current `main`. One feature commit
  (`db18b6b`, plus a merge of `main` as `b4944d8`):
  - `.github/workflows/test-reports.yml`
  - `.github/workflows/test.yml`
  - `test/ci_metrics_test.dart`
  - `tool/ci_metrics.dart`
  - `tool/ci_metrics.md`
  
  747 insertions: test times and coverage kept in R2, with a report workflow.
- **`PR-history-map` is no longer a feature merge.** Its History work is already in `main`:
  - commit-pick menu and Unmerged map: `3e3efdf`
  - tooltip placement: `23a5bc3`
  
  The branch is based on the old `main`, and its only unique content is the docs:
  `merge.md` and `coordinate.md`. Do **not** merge the branch itself.
- **The rehearsal branches are local throwaways.** `PR-merge-rehearsal`,
  `PR-merge-rehearsal-safety`, `PR-merge-rehearsal-compress`, `PR-merge-rehearsal-test`, and
  `PR-merge-rehearsal-harness` were dry runs. They are not merge candidates.
- **`PR-crawl-rules` is merged, but its worktree is dirty.** `C:\Users\jazzo\ws\nvimos-ops-crawl-rules`
  has uncommitted changes in `lib/local/browser.dart`, `lib/local/crawl_cli.dart`, `lib/main.dart`,
  `test/crawl_cli_test.dart`, and the Windows runner files. That work is on no branch.
- **Two untracked docs sit in the main checkout:** `doc-wip/readme.2026-12-07.bug-planting.md`
  and `doc-wip/readme.2026-12-07.test-optimize.md`.

### Recommendations for next steps

#### 1. Review and merge `PR-ci-metrics` (the only real merge left)

- Read `tool/ci_metrics.md` and the two workflows.
- Check the R2 credentials/secrets and retention policy, and that the workflow cannot fail closed
  when the report service is unavailable.
- Run `flutter test test/ci_metrics_test.dart` and `flutter analyze` on the branch.
- Open/merge it as its own PR against `main`; do not fold it into anything else.

#### 2. Rescue the docs from `PR-history-map`, then delete the branch

- Cherry-pick only `merge.md` and `coordinate.md` onto a fresh branch from `main` and open a docs
  PR, or copy them into the existing docs flow.
- Do not merge `PR-history-map`: it is based on the old `main`, and its feature commits are
  already represented in `main` under different SHAs. A branch merge would be noisy and could
  undo newer work.
- After the docs are saved, delete the branch and its worktree.

#### 3. Remove the rehearsal branches

They did their job: all five stages cherry-picked cleanly and the combined train ran 1,185 tests
twice with only environment/load flakes. Delete the rehearsal worktrees and branches after the
docs are rescued.

#### 4. Decide the dirty `PR-crawl-rules` worktree

- Run `git -C C:\Users\jazzo\ws\nvimos-ops-crawl-rules diff` and decide whether the changes are
  wanted.
- If yes: create a fresh branch from `main`, commit them, run the crawl tests, and open a PR.
- If no: restore the worktree and remove it.
- Do not merge the worktree as-is; the branch itself is already in `main`.

#### 5. Triage the two untracked `doc-wip` files

- Keep them with a commit if they are still useful.
- Delete them if they were scratch notes.
- Do not leave them indefinitely as invisible work.

#### 6. Optional cleanup

- Prune `origin/PR-night` and the old merged `PR-*` branches after a short bake period.
- Remove the old per-branch worktrees once no one needs to inspect them.
- Keep `PR-ci-metrics` until it is merged.

### What not to do

- Do **not** merge `PR-history-map` as a branch. Its feature is already in `main`; only the docs
  are unique.
- Do **not** merge any `PR-merge-rehearsal*` branch.
- Do **not** merge the dirty `PR-crawl-rules` worktree without a fresh branch and tests.

---

### Historical plan (before the big merge)

The section below is the pre-merge plan, kept for the improvement notes and review questions. It
is not the current status.

### Review this first

The work that was uncommitted in the main checkout is now committed on branch `PR-history-map`
(intended as a draft PR once the push permission is available).

It contains two History features:

- right-click a commit and **Put in base** / **Put in head** for the Pull request view;
- the **Unmerged map**: a full-pane, toggleable History sub-mode (`u` or the hub button) that
  draws the current branch and the local branches not merged into it, with stacked branches by
  depth.

The relevant tests are:

- `test/history_view_test.dart`
- `test/shell_modes_test.dart`
- `test/history_unmerged_test.dart`

The merge plan itself is this file.

#### Reviewer guide

Look at these in order:

1. `merge.md` — the merge order and the per-branch improvement notes. Is the order right?
2. The Unmerged map — `u` in History, then hover the nodes. Is a full-pane sub-mode the
   right surface, and is the "elsewhere" rule for branches off merged branches right?
3. The commit pick menu — right-click a commit. Should head always switch to Pull request,
   or only after base was also chosen from History?
4. The branch inventory — are any branches missing from the plan, or should any be dropped
   instead of merged?

Open questions for reviewers:

- Should the Unmerged map include remote-tracking branches in v1?
- Should a branch stacked on an already-merged branch appear under the root with a dashed
  edge, or stay in "elsewhere" until the forest view?
- Should the map remember its open/closed state per repository?
- Is `PR-night` worth keeping as an integration branch, or should it be replaced by a
  short-lived release branch?

#### Files in the review branch

Changed:

- `lib/state/history.dart`
- `lib/state/history_graph.dart`
- `lib/ui/history/graph_list.dart`
- `lib/ui/history_view.dart`
- `lib/ui/shell_modes.dart`
- `test/history_view_test.dart`
- `test/shell_modes_test.dart`

New files:

- `lib/state/history_unmerged.dart`
- `lib/ui/history/unmerged_map.dart`
- `test/history_unmerged_test.dart`
- `coordinate.md` (live status for the merge review)

Also untracked in the checkout, not part of this feature:

- `doc-wip/readme.2026-12-07.bug-planting.md`
- `doc-wip/readme.2026-12-07.test-optimize.md`

### The big finding

There are no open GitHub PRs. The unmerged work is 20 local `PR-*` branches (19 also on
`origin`). `PR-night` already contains the unique commits of 18 of the other 19 branches. Only
`PR-git-standin` has work that is not in `PR-night`.

So the real merge candidates are:

1. `PR-night` as the integration train, or better: its individual feature branches, and
2. `PR-git-standin`, which is `PR-night` plus the GitTape pilot.

Do not open 20 PRs. Ten branches are clean one-to-five-commit branches off `main`; ten are
stacks whose diff against `main` is 28–62 commits. Stacked branches must be rebased or
cherry-picked onto `main` before they can be reviewed as PRs.

Review links for the clean branches:

- https://github.com/nvimos/ops/compare/main...PR-proofs
- https://github.com/nvimos/ops/compare/main...PR-ci-paths
- https://github.com/nvimos/ops/compare/main...PR-connect-cancel
- https://github.com/nvimos/ops/compare/main...PR-alt-letters
- https://github.com/nvimos/ops/compare/main...PR-focus-regressions
- https://github.com/nvimos/ops/compare/main...PR-safe-actions
- https://github.com/nvimos/ops/compare/main...PR-safe-merge
- https://github.com/nvimos/ops/compare/main...PR-interactive-reset
- https://github.com/nvimos/ops/compare/main...PR-measure

### Branch inventory and merge decision

| Branch | Own work | Stack / base | Decision |
|---|---|---|---|
| `PR-history-map` | History commit-to-PR picks and the Unmerged map; this file | clean, `main` | Review now, then merge after phase 1. |
| `PR-night` | integration of almost everything, plus cleanup and test speed; 62 commits, 125 files | `main` | Do not merge as one PR. Use as the integration branch, or split. |
| `PR-git-standin` | GitTape pilot: seven remote-branch cases replay saved git answers | `PR-night` + 1 | Improve and merge after the test-speed work. |
| `PR-test-speed` | waits instead of sleeps, real git, repository templates, core-count concurrency | `PR-night` stack | Merge with the test infrastructure batch. |
| `PR-key-catalog` | one key catalog, Help generated from it, table-by-table drift test | `PR-trim` / cleanup stack | Merge in the compression batch; best structural compression. |
| `PR-trim` | one settings checkbox line instead of two | `PR-night` stack | Small, low risk; merge with compression. |
| `PR-safe-pick` | shown-lines hunk discard; conflict pick keeps bytes/BOM and drops diff3 base | `PR-safe-writes` stack | Merge with the safety batch after relay compatibility is checked. |
| `PR-safe-holes` | merge failure keeps edits/ignored files; case-only untracked check | `PR-safe-merge` stack | Merge with safety. |
| `PR-safe-writes` | Dirname file re-read; planning edit queue; CRLF/BOM; archive fences; prefs re-read | `PR-plan-tonight` stack | Merge with safety. |
| `PR-plan-tonight` | 22-line PLAN note | `PR-night` stack | Fold into the docs update; do not merge as its own PR. |
| `PR-focus-regressions` | modifier+letter fix; Escape closes the ref filter | clean, `main` | Merge early. |
| `PR-safe-merge` | refuse before moving base; rename-aware; untracked-in-the-way check | clean, `main` | Merge with safety. |
| `PR-safe-actions` | confirmation target captured before the dialog; literal pathspecs | clean, `main` | Merge with safety. |
| `PR-alt-letters` | Alt/Meta+letter is not a plain command; AltGr still types | clean, `main` | Merge early. |
| `PR-review-fixes` | four test/interactive harness fixes | stack on harness work | Fold into `PR-interactive-reset`; do not keep separate. |
| `PR-connect-cancel` | Cancel ends a pending connect; socket closes | clean, `main` | Merge early. |
| `PR-test-upkeep` | one commit, already in `PR-connect-cancel` | clean, `main` | Drop after `PR-connect-cancel`. |
| `PR-interactive-reset` | soft reset between interactive cases through a command file | clean, `main` | Merge after the real-window run. |
| `PR-proofs` | Shift+P in Help; parity skips honestly; `verify-maintain` passes with accepted infos | clean, `main` | Merge early. |
| `PR-ci-paths` | Windows-only drive-root skip | clean, `main` | Improve first: fix the platform bug instead of skipping. |
| `PR-measure` | measurement note before compressing | clean, `main` | Fold into docs, then drop. |

Not in scope: `PR-crawl-rules` is already merged into `main`; `origin/fix-tests` and
`origin/test-deep-seek` are older non-PR branches.

### Merge order

#### Phase 0: review

1. Publish `PR-history-map` as a draft PR.
2. Let reviewers read this file and the History feature.
3. Collect feedback on the two History features and on the merge order.

#### Phase 1: small, independent, high-value

Merge these clean branches first, one small PR each or one reviewed batch:

1. `PR-proofs`
2. `PR-ci-paths` (after the platform fix)
3. `PR-connect-cancel`
4. `PR-alt-letters`
5. `PR-focus-regressions`

Why first: tiny diffs, direct correctness and proof improvements, no dependency on the safety
stack.

#### Phase 1.5: History review branch

After review, merge `PR-history-map` (the commit pick menu and the Unmerged map). It auto-merges
cleanly after phase 1, as rehearsed below. Land it before the larger History or shell changes.

#### Phase 2: safety

Merge in this order, using their own commits rather than the stack diffs:

1. `PR-safe-actions`
2. `PR-safe-merge`
3. `PR-safe-holes`
4. `PR-safe-pick`
5. `PR-safe-writes`

Why this order: actions establishes the target-freezing pattern; merge builds the preflight
checks; holes adds failure handling; pick adds relay line identity and byte preservation; writes
adds the durability fixes. Keep the tests from each branch.

#### Phase 3: compression

1. `PR-key-catalog`
2. `PR-trim`
3. the cleanup commits (`ops: delete members`, `local: trim StatusRow`, `Tip`, etc.)

Why: this is real deletion and dedupe, not new layers. Land it before the next feature wave.

#### Phase 4: test infrastructure

1. `PR-test-speed`
2. `PR-git-standin`

Why: test speed makes every later review cheaper. GitTape depends on the repository templates,
so land the templates first. Run `NVIMOS_GIT_TAPES=verify` on one platform after any git update.

#### Phase 5: harness

1. `PR-interactive-reset` with `PR-review-fixes` folded in

Run `make test-interactive` on a real window before merge.

#### Phase 6: docs

1. Fold `PR-measure` and `PR-plan-tonight` into the surviving docs.
2. Trim `CLAUDE.md` and `PLAN.md` as described in the compression notes.
3. Delete the temporary `test-maintain` / `verify-maintain` after release26.

### Rehearsal (2026-12-08)

The merge is rehearsed in local worktrees. Nothing here is pushed. Each stage cherry-picks only
the branch’s own commits, so no stack diff is merged.

| Stage | Branch | What it adds | Result |
|---|---|---|---|
| 1 | `PR-merge-rehearsal` | `PR-proofs`, `PR-ci-paths`, `PR-connect-cancel`, `PR-alt-letters`, `PR-focus-regressions`, `PR-history-map` | Clean merges. 118 targeted tests, then 84 History/shell tests. |
| 2 | `PR-merge-rehearsal-safety` | safety tips: actions, merge, holes, pick, writes (with their improvements) | Clean cherry-picks. 82 targeted tests. |
| 3 | `PR-merge-rehearsal-compress` | cleanup commits, `PR-trim`, `PR-key-catalog` | Clean cherry-picks. 124 targeted tests. |
| 4 | `PR-merge-rehearsal-test` | test-speed commits, `PR-git-standin`, CI verify step | Clean cherry-picks. 19 of 20 tests passed; the only failure is the known ssh-environment test. |
| 5 | `PR-merge-rehearsal-harness` | `PR-interactive-reset`, its review fixes, `PR-measure`, `PR-plan-tonight` | Clean cherry-picks. 20 harness tests passed. |

`flutter analyze --no-fatal-infos` shows only the 3 known infos at every stage. The combined
harness branch is the big-merge candidate.

The first full `make test` on `PR-merge-rehearsal-harness` ran 1,185 tests:

- **1,182 passed.**
- One real failure: `pointer_size_test` found the Unmerged map’s `Tooltip(` without the pointer
  delegate on the same line. Fixed on `PR-history-map` (`0158d89`) and cherry-picked to the
  rehearsal (`5e68117`); the test now passes.
- `remote_branches_test` “fetch runs without a prompt…” fails when the machine has no ssh setup
  for `GIT_SSH_COMMAND`; environment, not a merge conflict.
- `remote_checkout_test` “the fast-forward bar…” timed out once under the full-suite load and
  passes on its own; likely a flake, not a merge conflict.

The second full run on the fixed rehearsal branch also ran 1,185 tests and passed 1,182. The
three failures were:

- the same ssh-environment case;
- the `remote_checkout_test` fast-forward bar timing out under load, which passes alone;
- `start_neovim_test` timing out once under load, which passes alone (4/4).

The tooltip failure is gone. No merge-related failures remain in the full suite; the remaining
three are environment/load flakes.

Known environment failures, not merge conflicts:

- `remote_branches_test` needs a machine ssh setup for `GIT_SSH_COMMAND`.
- `local_merge_test` can exceed the repo’s 11 s per-test limit; use the 55–60 s timeout.

### Improvement notes

These are the concrete improvements to make on the branch tips before or during merge.

#### PR-night

Do not merge as one PR. Split by feature. Keep it local as the integration branch. Remove the
merge commits from any branch promoted to `main`.

#### PR-git-standin

Run `NVIMOS_GIT_TAPES=verify` in CI on one platform. Keep the tape limited to app logic; real git
behaviour stays on real git. The saved answers are git-version-sensitive: they were recorded with
Git for Windows 2.46.2, and a newer 2.56.1 produced different answers. Pin the CI git or re-record
the tapes before relying on this step.

#### PR-test-speed

Cap concurrency on shared CI instead of always using physical cores. Keep the empty-temp-dir
check independent of the process-killing cleanup. Document that template copies share hashes and
commit times, and that lock files are deliberately skipped.

#### PR-key-catalog

Shrink the 12-table allowlist over time. The next step is generating PLAN’s Keys table from
`keyTable`, or making the allowlist fail on additions and removals separately. Keep Help and PLAN
in sync with one source.

#### PR-trim

Add a widget test for the enabled and disabled `_CheckLine` tooltip and tap target.

#### PR-safe-pick

Check that the relay accepts the new `lines` payload; if not, version-gate it. The branch now has
tests for a missing final newline and a missing end marker, and a comment at the Nvim backend’s
`discardHunk`. Keep the binary-conflict case on the list; the relay dependency is still external.

#### PR-safe-holes

Add a test where `stash create` fails, and a repository with no initial commit. Keep the error
text actionable when the edits are left in the stash.

#### PR-safe-writes

Canonicalize the `oneAtATime` queue key; use one reserved temp suffix and document it. Add a
network-drive/in-place-fallback test. Add a test for a user file whose name ends in the temp
suffix.

#### PR-plan-tonight

Fold into the post-release changelog after the branches land. Do not keep a planning note on a
feature branch.

#### PR-focus-regressions

Move the modifier rule into one shared key entry point. Add Meta and AltGr coverage in every view
that reads `e.character`.

#### PR-safe-merge

Add a false-positive test for a rename where the untracked file is not the rename target. Keep
the preflight read-only and preserve the branch rollback.

#### PR-safe-actions

Consider content hashing (or an inode) instead of size+mtime for `DeleteTarget`. Cap the diff
snapshot used by `DiscardTarget`. Keep the literal-pathspec tests.

#### PR-alt-letters

Centralize `commandChar` in `KeySequence.press` so a new view cannot forget it. Add a scan test
for direct `e.character` use.

#### PR-review-fixes

Fold into `PR-interactive-reset`. Do not keep a separate test-only PR stack.

#### PR-connect-cancel

Add a success-after-cancel test and a simultaneous timeout+cancel test. Clear `_abort` on every
failure path so a later connect cannot inherit it.

#### PR-test-upkeep

Drop after `PR-connect-cancel`.

#### PR-interactive-reset

Run the real-window suite before merge. Add a reset timeout/error answer and document what the
reset does not clear (filter text, repository changes).

#### PR-proofs

Merge early. Keep `verify-maintain` able to pass while it is temporary. Make the accepted info
list shrink-only instead of accepting every info.

#### PR-ci-paths

Do not skip the drive-root case. Fix `canonicalPath` to use the injected `Env.isWindows` path
rules, then keep the test on all platforms.

#### PR-measure

Fold the actionable findings into `bugs.md` or the maintain-compress doc. Keep one dated
measurement section, then delete the standalone file.

### Preparations for the big merge

- [ ] Publish `PR-history-map` and this file for review.
- [ ] Review the two History features and the merge order.
- [ ] Rebase or cherry-pick the clean branches onto `main`; keep only their own commits.
- [ ] Create draft PRs for the clean branches after their improvements.
- [ ] Do not open PRs for stack branches until their base is merged.
- [ ] Delete or repoint the branches whose work is already in `PR-night`.
- [ ] Run `make analyze` and the targeted tests on every changed tip.
- [ ] Run `make test` on the integration branch before merging the big batches.
- [ ] Run `make verify-maintain` while it is still temporary.
- [ ] Run `make test-interactive` after `PR-interactive-reset`.
- [ ] Run `NVIMOS_GIT_TAPES=verify` on one platform after GitTape changes.
- [ ] Keep a rollback plan: merge one phase at a time; do not merge `PR-night` as one commit.

### Merge commands for a clean branch

```sh
git switch main
git pull --ff-only
git merge --no-ff PR-proofs
# run make analyze and the branch's targeted tests
git push origin main
```

For a stacked branch, create a clean branch from `main` and cherry-pick only its own commits:

```sh
git switch -c PR-clean-safe-actions main
git cherry-pick <safe-actions-commits>
git push origin PR-clean-safe-actions
```

### Success metric

Not fewer files alone. Fewer files an expert must open to change one behaviour, and one
authoritative place for keys, git shapes, and session status, with tests that fail when those
places drift.

## Part 2: the status board (coordinate.md)

## Coordination

Last updated: 2026-12-08

This file is the live status board for the merge review. `merge.md` is the plan; this file is
where the work is right now.

### Right now

- **The big merge is done.** `main` is `4c9beda` and in sync with `origin/main`. The old
  `PR-night` and the 20-branch set are merged.
- **The only real merge left is `PR-ci-metrics`**, pushed as `origin/PR-ci-metrics`, clean, and
  based on current `main`.
- **`PR-history-map` is no longer a feature merge.** Its History work is in `main` via
  `3e3efdf` and its tooltip fix via `23a5bc3`. Only `merge.md` and this file are unique.
- No open GitHub PRs.

### What I am doing now

1. Triaging the remainder using `merge.md`: `PR-ci-metrics`, the docs from `PR-history-map`,
   the rehearsal branches, the dirty crawl-rules worktree, and the untracked docs.
2. Keeping `merge.md` and this file accurate after the big merge.
3. Preparing the docs rescue or a docs PR once push is allowed.

The five branch-tip improvements are all in `main` through `PR-night`.

### Done

#### Feature work

- Commit right-click menu: **Put in base** / **Put in head**.
  - Base stays in History with a confirmation.
  - Head switches to Pull request.
- History **Unmerged map**:
  - `u` or the hub header button.
  - Full-pane graphical tree of the current branch.
  - Merged branches excluded; stacked branches shown by depth.
  - “Elsewhere” count for unmerged branches not under the current root.
  - Hover tooltips, loading, error and empty states.
- `merge.md` and this file.
- Full-suite fix: the Unmerged map’s tooltip now keeps `positionDelegate: pointerTooltipPosition`
  on the `Tooltip(` call, so `pointer_size_test` passes. Commit `0158d89`.

#### Branch-tip improvements committed locally

| Branch | Commit | What changed |
|---|---|---|
| `PR-ci-paths` | `27289cc` | `canonicalPath` honours the injected platform rules; drive-root test runs on every platform again. |
| `PR-connect-cancel` | `5c047d3` | `_abort` cleared before completion and on failure; success-after-cancel and cancel+timeout tests. |
| `PR-safe-writes` | `64d217e` | `oneAtATime` keys normalized; temp suffix named and shared with the watcher; four new tests. |
| `PR-git-standin` | `e3f9007` | CI step runs `NVIMOS_GIT_TAPES=verify` on Windows against real git. Caveat: the tapes were recorded with Git for Windows 2.46.2; a newer git 2.56.1 produced different answers, so the CI step needs a pinned git or re-recorded tapes. |
| `PR-safe-pick` | `da3df7c` | Tests for a missing final newline and a missing end marker; comment the relay dependency of the `lines` payload. |

#### Merge rehearsal

The rehearsal branches cherry-pick only the branches’ own commits, never their stack diffs.

| Stage | Branch | Adds | Result |
|---|---|---|---|
| 1 | `PR-merge-rehearsal` | proofs, ci-paths, connect-cancel, alt-letters, focus-regressions, history-map | 118 tests, then 84 History/shell tests |
| 2 | `PR-merge-rehearsal-safety` | actions, merge, holes, pick, writes + their improvements | 82 tests |
| 3 | `PR-merge-rehearsal-compress` | cleanup, trim, key-catalog | 124 tests |
| 4 | `PR-merge-rehearsal-test` | test-speed, git-standin, CI verify | 19/20; the failure is the known ssh-environment test |
| 5 | `PR-merge-rehearsal-harness` | interactive-reset, review-fixes, measure, plan-tonight | 20 harness tests |

Every stage is clean on cherry-pick and on `flutter analyze --no-fatal-infos` except the 3 known
infos. Stage 5 is the combined big-merge candidate.

### In progress

- Review and merge `PR-ci-metrics` (the only real merge left).
- Rescue `merge.md` and `coordinate.md` from `PR-history-map`; do not merge the branch.
- Decide the dirty `PR-crawl-rules` worktree and the two untracked `doc-wip` files.
- Delete the rehearsal branches after the docs are safe.

The last full rehearsal run: 1,185 tests, 1,182 passed; the remaining three were environment/load
flakes that pass alone.

### Planned

#### Improvements still to land

1. `PR-trim`: widget test for the enabled/disabled checkbox line.
2. `PR-safe-merge`: false-positive test for a rename whose untracked file is unrelated.
3. `PR-safe-actions`: content hash or inode for the delete target; cap the discard diff snapshot.
4. `PR-safe-holes`: failing-stash and no-initial-commit tests.
5. `PR-proofs`: make the accepted analyzer infos shrink-only instead of accepting every info.
6. `PR-test-speed`: cap concurrency on shared CI; keep the leak check independent.
7. `PR-interactive-reset`: run the real-window suite, add a reset timeout/error answer, document
   what reset does not clear.
8. `PR-key-catalog`: shrink the allowlist or generate PLAN’s Keys table from `keyTable`.
9. `PR-measure` / `PR-plan-tonight`: fold into the surviving docs and drop.

#### Merge preparation

1. Push `PR-history-map` and open a draft PR.
2. Get review on the two History features and on `merge.md`.
3. Rebase or cherry-pick the clean branches onto `main`.
4. Create draft PRs for the clean branches after their improvements.
5. Rehearse phase 2 (safety), phase 3 (compression), phase 4 (test infrastructure), phase 5
   (harness) in the rehearsal worktree.
6. Run the full suite on the rehearsal branch.
7. Merge phase by phase after review.

### Worktree map

| Worktree | Branch | Purpose |
|---|---|---|
| `nvimos-ops` | `PR-history-map` | Review branch: History features, `merge.md`, this file. |
| `nvimos-ops-merge-rehearsal` | `PR-merge-rehearsal` | Stage 1: early merge order. |
| `nvimos-ops-merge-rehearsal-safety` | `PR-merge-rehearsal-safety` | Stage 2: safety tips. |
| `nvimos-ops-merge-rehearsal-compress` | `PR-merge-rehearsal-compress` | Stage 3: cleanup and key catalog. |
| `nvimos-ops-merge-rehearsal-test` | `PR-merge-rehearsal-test` | Stage 4: test speed and GitTape. |
| `nvimos-ops-merge-rehearsal-harness` | `PR-merge-rehearsal-harness` | Stage 5: interactive harness and docs; full big-merge candidate. |
| `nvimos-ops-ci-paths` | `PR-ci-paths` | Improved. |
| `nvimos-ops-connect-cancel` | `PR-connect-cancel` | Improved. |
| `nvimos-ops-safe-writes` | `PR-safe-writes` | Improved. |
| `nvimos-ops-git-standin` | `PR-git-standin` | Improved, with the git-version caveat. |
| `nvimos-ops-safe-pick` | `PR-safe-pick` | Improved. |
| other `nvimos-ops-*` | `PR-*` | Waiting for review/merge in the plan. |

### Risks

- GitTape’s saved answers are git-version-sensitive. The CI verify step is only useful if CI runs
  the same Git for Windows as the recordings, or if the tapes are re-recorded for the runner’s git.
- The combined rehearsal is clean on cherry-pick and targeted tests. Two full runs both found only
  environment/load flakes after the tooltip fix; every failing test passes alone.
- The full suite is slower than the 55 s per-test budget on this busy machine; use the documented
  longer timeout for `local_merge_test` and treat one-off timeouts as flakes only after a rerun.
- `test/local_merge_test.dart` can exceed the repo’s 11 s per-test limit on this machine (~20 s on
  one untouched case). Run it with a raised timeout before treating a timeout as a regression.
- `remote_branches_test` “fetch runs without a prompt…” fails where the machine has no ssh setup
  for `GIT_SSH_COMMAND`; that is an environment failure, not a merge conflict.
- The review branch and the improved tips are local; nobody outside this machine can see them yet.

### Blocker

`git push` is rejected by the shell permission layer. To publish the review branch and open the
draft PR:

```sh
git switch PR-history-map
git push -u origin PR-history-map
gh pr create --draft --base main --head PR-history-map \
  --title "History: unmerged map and commit-to-PR picks" \
  --body-file merge.md
```

The branch-tip improvements also need pushing before they can be reviewed as PRs. They are
committed locally and stay on their own branches.

### Review focus

- Is the Unmerged map the right surface and the right v1 scope?
- Is the “elsewhere” rule for branches off merged branches acceptable?
- Should head always switch to Pull request, or only after base was also chosen from History?
- Is the merge order in `merge.md` right?
- Is `PR-night` worth keeping as an integration branch?

### Change log

- 2026-12-08: `merge.md` and the review branch created; five improvements landed; all five rehearsal
  stages cherry-pick cleanly; the full suite found and fixed a tooltip delegate bug; the second
  full run is green apart from environment/load flakes; push blocked.
