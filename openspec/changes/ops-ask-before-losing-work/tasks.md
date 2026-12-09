# Tasks

Proposal: `ops-ask-before-losing-work`. Backlog: TASK-289 … TASK-291. The case numbers are the
proposal's.

## 1. Merging (TASK-289)

- [x] 1.1 case 1, Merge again asks about a waiting merge — Ops `787eae6`, relay `b5b36d3`
- [x] 1.2 case 2, "Rebase and merge" says which resolutions it drops — `01b8437`, relay `3b03137`
- [x] 1.3 case 3, conflicts gone: ask when the merge holds work — `76c6cd0`

## 2. Switching and updating branches (TASK-290)

- [x] 2.1 case 4, Checkout and discard lists the files it overwrites — Ops `f72499a`, relay `67a9e1f`
- [x] 2.2 case 5, fast-forward: the same list, also with a clean tree — `be0a2ea`
- [x] 2.3 case 6, switch with a clean tree asks about ignored files — `95b865f`
- [x] 2.4 a rebase asks before ignored files are written over or removed — Ops `66d0a42`, relay
  `1f68ab7`; an untracked file in the way refuses the rebase

## 3. Ignoring files (TASK-291)

- [x] 3.1 case 7, Ignore and untrack asks before dropping a staged version — Ops `83ef23b`

## Verify

Hands-on checks, kept apart from the build steps.

- [x] case 1: merge with a conflict, resolve one file, restart Ops, press Merge — widget test
- [x] case 2: have the base move during an open merge, then read the rebase question — widget test
- [x] case 3: make the conflicts go away under a merge with a resolved file — widget test
- [x] case 4: switch with changes and an untracked file the target has — verify run 2026-12-09
- [x] case 5: fast-forward with an ignored file that upstream tracks — widget test
- [x] case 6: switch with a clean tree and an ignored file the target tracks — verify run 2026-12-09
- [x] case 7: stage, change again, ignore and untrack — verify run 2026-12-09

The verify run drove the real app with real keys, local backend, Ops `2464a78`
(`results/verify/result-2464a78.json` in `nvimos/ops`). "Widget test" means the views on real git and
real files in `flutter test`, run 2026-12-09 at `c244ad2`; no real window, no restarted app.
