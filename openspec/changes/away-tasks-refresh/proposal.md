# Away Team: away-tasks refresh (`make away-refresh`)

Tags: away, make, openspec, tasks
Status: Approved, 2026-12-15 (Project Director). Not built. Milestone: release26.
Builds on: `away-agent-tasks` (the away-tasks.md contract)
Code: `ws/nvimos-away-team`

## Why

Approving a proposal does not automatically put its work on the task board —
that gap was hit on 2026-12-13 (prefix matching approved, away-tasks.md not
updated). The rule "approval updates away-tasks.md" is now in CLAUDE.md, but
the PM is a person; the sync should also be mechanical.

## The gap this fills

`away-tasks.md` is the away-contract file (agents resume from it, away counts
it). Approved-but-unimplemented proposals live in
`nvimos-meta/openspec/changes/*/proposal.md` with checkbox-less task text.
Today nothing connects the two.

## Proposed behaviour

- A `make away-refresh` target in the project's Makefile (part of the resume
  contract template) scans the configured proposals directory
  (`openspec/changes/*/proposal.md`, overridable via a variable), finds
  proposals whose Status line is Approved (or later) and that still have
  unimplemented work, and appends one checkbox task per unfinished proposal
  to `away-tasks.md`:
  `- [ ] Implement <proposal-name> (openspec: <path>)  Done when: <status
  line says implemented>` — never duplicating a task that is already there
  (matched by the `openspec: <path>` marker), never ticking or removing
  existing lines.
- Implemented proposals are recognised the same way the tasks list is: a
  proposal is "done" when its Status says Implemented/Done, or when the task
  line it generated was ticked. The target prints what it added and what it
  skipped, and leaves everything it does not understand alone.
- Idempotent: running it twice adds nothing the second time.

## Where the logic belongs (PM recommendation)

In the Makefile/sh, NOT in the away binary. The scan depends on the openspec
directory convention, which is a nvimos-meta project convention, not an away
concept; away is agent- and project-agnostic by design (D36, the resume
contract keeps agent knowledge in the Makefile). A make target keeps the
convention where it lives and costs away nothing. If a second project adopts
the same convention, promote then — possibly as an `away tasks sync`
subcommand — with the format generalised.

## Not in this version

- Parsing proposal bodies into sub-tasks (one task per proposal is enough).
- Bidirectional sync (ticking boxes in proposals from away-tasks.md).
- Any change to the away binary.

## Open questions

- Owner call: keep it out of the away binary (PM recommendation, above) or
  add a generic `away tasks sync <dir>` that the make target wraps?
- Should `away-refresh` run automatically at the end of `away-resume`
  sessions (the agent might have just implemented a proposal)?
