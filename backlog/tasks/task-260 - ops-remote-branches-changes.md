---
id: TASK-260
title: 'ops: Changes remote checkout (Detach / Track it / Ask) and settings'
status: Needs Test
assignee: []
created_date: '2026-12-03'
labels:
  - project:ops
  - git
  - ui
  - settings
dependencies:
  - TASK-259
ordinal: 260000
---

## Description

OpenSpec change `ops-remote-branches`, the Changes and settings slice. Picking a remote branch that
no local branch tracks follows **Picking a remote branch**: Detach (default), Track it or Ask.
Uncommitted changes keep today's `CheckoutHow` guard. A small per-repository pref helper carries
both settings of the change (the second, **Fetch remotes automatically in History**, is read by
TASK-263) and History's ticks (TASK-262).

## Checks

- [ ] Detach: `checkout(sha, how:)`; header `detached at <remote>/<name>` (short sha otherwise);
      `Branches.current` null; `Session.switchingTo` cleared, no 15 s `…`
- [ ] Track it: `git switch --track <remote>/<name>`; refused with a short message when the local
      name exists (also the same name on two remotes)
- [ ] Ask: dialog with the name filled in and editable, a clash shown under the field; Track it or
      Detach
- [ ] uncommitted changes: the stash / discard guard, as any switch
- [ ] fast-forward bar for the checked-out branch when behind its upstream and not ahead (as in
      TASK-261), behind the same guard
- [ ] Help: Tasks branch marks and stack features are quiet while detached
- [ ] `Prefs` per-repo value helper: global value, optional override per repo, unticking drops it;
      not the rail's `projectRails`
- [ ] Settings: both entries with "for this repository only", the word "remote" in each
- [ ] tests: detach (header, `current`, `switchingTo`), track, clash, Ask, the guard; the helper
      global vs one repo

## Verify

Hands-on checks, kept apart from the build steps.

- [x] pick `origin/<branch>` with no local twin: detached checkout, the header says so at once
- [x] with an edited file: the switch asks stash or discard first
- [x] Track it for this repository only: a local branch here, another repo still detaches
- [x] Track it when the local name exists: refused; Ask takes another name
- [x] checked-out branch behind its upstream: the bar asks; Fast-forward updates the working tree

## Notes

- 2026-12-19 (TASK-407, run 20261219T120856Z, branch `PR-verify-remote-branches`): real-window cases `verify-remote-detached-checkout`, `verify-remote-checkout-dirty`, `verify-remote-fast-forward` verified 3/3 each in `results/verify/verify-remote-branches/report-2.md` (fresh run at HEAD). Plain/widget proof for the other two boxes in `test/remote_checkout_test.dart` (12 passed): new test "Track it for one repository only: there it tracks, another repository still detaches" opens two real repos sharing prefs (repo A own Track it creates local `fix-login` tracking `origin/fix-login`; repo B global Detach still detaches at `m1/mac-run/main`), and existing tests "Track it: a local branch of the same name tracks the remote one", "a name that is taken is refused: a local twin, the same name on two remotes", "Ask dialog: the name is filled in; a clash shows under the field and blocks Track it". `make analyze` clean.
- 2026-12-19 (run 20261219T121849Z, commit `77e69af`): final clean `report-8.md` (`result-b21d490-8.json`) verifies the three `verify-remote-*` cases 3/3 each; `remote_checkout_test.dart` 12/12 with the 30 s timeout on the two-repo Track-it test.
