---
id: TASK-268
title: 'ops: split PLAN.md into a plan-md/ folder, PLAN.md a short index'
status: Needs Test
assignee: []
created_date: '2026-12-07'
labels:
  - project:ops
  - planning
  - docs
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 268000
priority: medium
---

## Description

Taken out of the OpenSpec change `agentic-planning` (which moved to Q1 2027): only the split of the
plan stays in release26.

`PLAN.md` in the ops repo is about 169 KB. An agent that changes one mode reads or searches all of
it, and no part of it has an owner. Replaying the merges since 2026-11-01 found one conflict in 32
merges where both sides edited it, so this is for size and ownership, not a conflict fix.

The user's request (2026-12-07):
- split the plan into several files in a `plan-md/` folder
- `PLAN.md` stays, as a short index and the place for cross-cutting rules
- not now: wait until the open branches are merged (start below)

How, from the proposal:
- follow the existing `##` headings, not a guessed mode map: `## The UI` (about 1,570 lines),
  `## Architecture` and `## General requirements` are the long blocks and come out first; a split of
  The UI into one file per mode only where it reads better
- a behavior lives in exactly one file; cross-area rules stay in the index, not copied
- the index links every file and says what it owns; no file without a link
- the Keys table lives in one place, not split across modes and a key file both
- move the text verbatim (fold markers, list style); no rewording in the same commit, so the move
  can be reviewed as a move

When to start: after the branches that touch `PLAN.md` are merged (on 2026-12-07: `PR-crawl-rules`,
the `PR-help-key` merge, `fix-tests`, and the uncommitted `PLAN.md` edits in the main checkout). The
split is itself the one change that conflicts with every open branch editing the plan, so it goes
in when none are open, as one commit, and branches made later start from it.

Everything that names `PLAN.md` follows the move: `CLAUDE.md` (the Keys table, "a new key goes into
three places", Build notes), the `update-plan` skill, `flutter*.md` idea files if they point at
sections, and the proposals that cite `PLAN.md` sections.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `plan-md/` holds the area files; `PLAN.md` is an index of links (one line per file, what it owns) plus the cross-cutting rules
- [ ] #2 no text lost or duplicated: the area files plus the index hold the old text, moved verbatim (checked with a line-by-line comparison)
- [ ] #3 the Keys table is in exactly one file
- [x] #4 `CLAUDE.md`, the `update-plan` skill and other references point at the new files
- [ ] #5 done in one commit while no open branch edits `PLAN.md`
<!-- AC:END -->

Merged 2026-12-08 (`88f258d`). `CLAUDE.md` and the `update-plan` skill point at `plan-md/` since
2026-12-09 (`8be7716`). The idea files name `PLAN.md`, the index, and stay; older proposals that cite
its sections were left as written.

## Verify

Hands-on checks, kept apart from the build steps.

- [x] open `PLAN.md`: every link opens its file, and each file says what it covers
- [x] find a mode's behavior (for example Add and Ignore's keys) from the index in two clicks
- [ ] an agent asked to update the plan after a change edits the right area file, not the index

Checked 2026-12-09 (Ops `b7d8ab3`): every link in `PLAN.md` resolves, no area file lacks a link, each has its title; the Keys table is one click from the index. Open: no agent was set to update the plan.
