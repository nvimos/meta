# Initiatives in Ops

Tags: ops, planning, ui
Status: Draft, thin outline (2026-12-07)

## Why

An initiative is a long-term goal that spans several projects, such as "verification first". A
milestone says when; an initiative says what the work adds up to, and can outlive several
milestones. Ops shows milestones and knows nothing about initiatives, so such a goal is only visible
by reading proposals one at a time.

This is mostly a matter of the interface.

## What it might do

- List the initiatives, each with its goal.
- Show the proposals and tasks that belong to one, across projects, and how far they are.
- Put a proposal or task into an initiative from the interface.

## Data

- For now in the planning repo only: an `Initiative:` line in a proposal, a tag or key on a task.
  Not in Linear.
- A first idea, not decided: `backlog/initiatives/i-0 - verification-first.md`, shaped like the
  milestone files.

## Related

`verify-agent-work` is the first initiative; its part 7 is this work.

## Open questions

- Where in Ops: a view in the Tasks mode, beside milestones, or something of its own?
- Does each initiative get a file, or is the `Initiative:` line enough?
- How are projects told apart when all their planning is in one repo?
- Does Backlog.md leave an unknown folder and line alone? Not checked.
