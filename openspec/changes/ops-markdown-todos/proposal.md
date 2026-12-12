# to-do lists from any Markdown file

Tags: ops
Status: To Do
Milestone: Q3 2027
Milestone-Id: m-4

A nice to have, not for the 2026 release.

## Why

Projects keep loose to-do notes in Markdown, outside the backlog. It would be handy to see
them in the same UI. Ops used to show one fixed kind, the legacy notes in the planning
folder's `legacy/`; that was removed to make room for this.

## The idea

A project says where its to-do files are. Ops reads the Markdown there and finds the items:
checklists with their marks, and perhaps plain lists that are not written as checklists.

## In the facets

If the files sit in a tree of folders, the facets show a flat list of the folders that
contain something. No tree.

## Open questions

- Where does a project say where its files are: `.nvimos`, or the planning config?
- Which plain lists count as to-dos, and which are just lists?
- Read-only, or can a box be ticked? Can an item be made into a task?

## The removed code

Legacy notes (the facet, list, detail, "Promote to task", the inbox entry and the parser)
were removed in Ops commit `6017c4f`; the watcher of `legacy/` in relay commit `1a9ac2a`.
`git show 6017c4f` shows what was there.
