# run Backlog.md through Ops on the command line

Tags: ops, cli
Status: To Do
Milestone: Q1 2027
Milestone-Id: m-3

An exploration, not a decision: whether this is worth building, or needed at all, is open.

## Why

Tasks in this folder follow Backlog.md's format, with rules of our own on top: project tags and
aliases, milestone ids, the Verify section, task numbers shared by every project. Ops knows these
rules. Backlog.md's own tool does not, and neither does an agent that edits the files by hand.

## The idea

- Ops gets a command-line mode. For tasks it hands the work to Backlog.md's tool and adds our
  logic around it.
- Listing and changing tags obey our rules: a list is filtered by the project of the repository
  one stands in, and a project tag is written the way we write it.
- Creating a task uses our format, on the shared numbering.

## Use cases

- In the AWAY-TEAM repository I list tasks and see its own and the shared ones, as in the window.
- An agent creates a task from a script. It gets the next free number, the project tag and our
  sections, without having read the rules.

## Technical

- The package is `backlog.md` on npm (command `backlog`); bun and Homebrew carry it too.
- Which commands pass straight through, which Ops wraps (list, edit, create) and which it does
  itself is the first thing to work out.
- Its save keeps front matter keys it does not know (read in `src/file-system/operations.ts` on
  `main`, 2026-12-12; not tried by running it).
- The rules live in Ops' Dart code. Whether a command-line mode can use them without starting a
  window is to be checked.

## Open questions

- Is it needed? The window and direct file edits may be enough.
- Should Ops install the tool when it is missing, run it without installing (`npx`), both, or
  neither? Installing changes the machine, so asking first is the likely default.
- Where is "the default location": npm's global folder, or a folder of Ops' own?
