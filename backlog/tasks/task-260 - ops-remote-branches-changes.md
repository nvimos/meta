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

- [ ] pick `origin/<branch>` with no local twin: detached checkout, the header says so at once
- [ ] with an edited file: the switch asks stash or discard first
- [ ] Track it for this repository only: a local branch here, another repo still detaches
- [ ] Track it when the local name exists: refused; Ask takes another name
- [ ] checked-out branch behind its upstream: the bar asks; Fast-forward updates the working tree
