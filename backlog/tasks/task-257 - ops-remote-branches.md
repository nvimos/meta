---
id: TASK-257
title: 'ops: remote branches and fetch in both backends'
status: Needs Test
assignee: []
created_date: '2026-12-03'
labels:
  - project:ops
  - git
  - project:backend
dependencies: []
ordinal: 257000
---

## Description

OpenSpec change `ops-remote-branches`, the backend slice. `branches()` stays local, so its callers
(`openTarget`, `merged`, the stack, Tasks links and inbox, Pull request seeding, History's bands)
keep their meaning, and `StatusStore`'s call on every git change costs no more. Remote branches and
fetch are new calls in both backends, for the picker and History.

Follow-ons: TASK-259 (picker), TASK-260 (Changes + settings), TASK-261 (Pull request), TASK-262
(History filter), TASK-263 (History auto-fetch).

## Checks

- [ ] `RepoBackend.remoteBranches()`: remotes (name, URL); remote branches (remote, the name under
      `refs/remotes/<remote>/` kept whole, sha, date, subject; `refs/remotes/<r>/HEAD` skipped by
      full ref name); per local branch its upstream and ahead / behind / gone from
      `%(upstream:track)` (`""`, `[ahead n]`, `[behind n]`, both, `[gone]`)
- [ ] cached until a fetch or a change under `refs/remotes` / `packed-refs`; a local ref change drops
      only the track counts; `StatusStore` never calls it
- [ ] `RepoBackend.fetch({String? remote})`: `fetch --prune` per remote, in parallel, killed after
      30 s; returns the failed remotes and whether a ref moved; raises only when all failed
- [ ] non-interactive: `GIT_TERMINAL_PROMPT=0`, `GCM_INTERACTIVE=never`, ssh batch mode with a
      connect timeout, a global `core.sshCommand` kept
- [ ] through `GitCommand` (no hooks); the TASK-205 preflight covers fetch and refuses a repo whose
      own config sets `core.sshCommand`, `credential.helper`, `remote.*.uploadpack` or
      `protocol.*.allow`
- [ ] `RepoBackend.fastForward(branch)`: the checked-out one with `merge --ff-only @{upstream}`
      (behind `CheckoutHow`), another with `fetch . refs/remotes/<r>/<n>:refs/heads/<branch>`;
      git refuses a non-fast-forward
- [ ] relay (`../nvimos-relay`, its own commit): `nvimos.git.remote_branches`, `nvimos.git.fetch`
      through `jobs.lua` (async, Neovim never blocks); an older relay degrades (no remote list, fetch
      missing reported as such)
- [ ] tests: a bare remote plus a second remote (`makeRepo()`, `keepForCleanup`): the list with a
      nested name, every track shape, fetch moved / unmoved / one remote down / a hung remote
      killed, the hostile-config refusal; fast-forward of the checked-out and of another branch,
      refused when diverged; both backends

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] in this repo (`origin` and `m1`) a debug probe lists both remotes' branches and the track (not tested 2026-12-19: no Mac available now)
      marks of `main`
- [ ] with the Mac asleep, a fetch of all remotes returns within about 30 s, `origin` fetched, `m1` (not tested 2026-12-19: no Mac available now)
      named unreachable; no prompt, Neovim stays responsive (relay)
