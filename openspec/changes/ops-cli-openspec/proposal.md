# run OpenSpec through Ops on the command line

Tags: ops, cli
Status: To Do
Milestone: Q1 2027
Milestone-Id: m-3

An exploration, not a decision: whether this is worth building, or needed at all, is open.

## Why

Changes and specs here follow OpenSpec, with our additions: the status and milestone lines, the
link to a task, the archive into a spec. Ops already runs `openspec archive` when the tool is
installed. Elsewhere the two know nothing of each other.

## The idea

- Ops gets a command-line mode. For changes and specs it hands the work to OpenSpec's tool and
  adds our logic around it.
- A change created this way has our header lines and, when wanted, its task in the backlog, so
  the two are linked from the start.
- Listing follows the project of the repository one stands in.

## Use cases

- I start an idea from a terminal and get a proposal and its task together, linked both ways.
- An agent archives a finished change; the spec is merged and the task's status follows.

## Technical

- The package is `@fission-ai/openspec` on npm (command `openspec`); to confirm before use.
- Which commands pass through, which Ops wraps (list, create, archive) is to be worked out,
  together with `ops-cli-backlog`: both need the same command-line mode.

## Open questions

- Is it needed beyond what the window and the skills that write proposals already do?
- Install when missing, run without installing (`npx`), both, or neither?
