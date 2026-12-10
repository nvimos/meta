# A merge view that keeps both lines of work

Tags: ops, merge, pull-request, diff
Status: Proposed (2026-12-10). Open questions below, to talk through with the user.
Backlog: TASK-309.

## Why

The Merge view (the conflict layout of Pull request and Changes) lists the conflicted files and,
per conflict, an "ours" box and a "theirs" box with a take button. It was meant to be modeled on
Meld, and it is not: there is no surrounding code, no result to look at, and nothing to edit
short of opening nvim. Worse, it only offers one side or the other. The conflicts we have are two
lines of development touching the same place (`PR-ti4-by-sonnet-task-266` against `main`): most
of the time I want what both sides did, not one of them.

Meld (seen 2026-12-10 on `interactive_snapshot.dart`) shows the shape that works: three whole
files side by side (ours, the result, theirs), every change a coloured band where it is, curved
links from each band to where it lands in the result, an arrow per band to bring it over, an
editable result, the three scrolling together, keys to the next and previous change. But Meld is
old, and it looks it. The view should look like Ops (the Split diff view's fonts, colours and
gutters), and borrow what newer tools learned.

## What newer tools do

- **VS Code's merge editor**: incoming, current and result panes; per conflict "Accept Incoming",
  "Accept Current" and **"Accept Combination"** (both, either order); a base pane on demand. Users
  report the combination is sometimes syntactically fine and logically wrong, so it is a
  suggestion to review, not an answer.
- **JetBrains**: the same three panes, plus "resolve simple conflicts" in one click (the hunks
  where only one side changed, or both made the same change), and a magic-wand per file.
- **zdiff3**: git's conflict style that shows the base and trims the common lines, so the real
  difference is small. Tools read better conflicts from it.
- **Mergiraf** (structural merge, tree-sitter): merges by syntax tree, not lines, so two methods
  added at the same spot, or an import added on each side, merge cleanly. On the Linux kernel's
  conflict history it resolved a share of them (428 of the 6,987 conflicts that stayed after
  git's own merge). It works as a git merge driver and falls back to lines when parsing fails.
  Dart is not among its languages yet, as far as found; Markdown, YAML, JSON and others are.
- **Language models**: recent benchmarks put the best at roughly 50–60% exactly right on real
  conflicts (Merge-Bench, 2026; Java studies), higher where grading is loose. A judge model also
  accepted resolutions that did not even parse, so a mechanical check (parse, analyze, tests) has
  to follow any model's answer.

The lesson: resolve automatically what is provably safe, suggest the rest, and check every
suggestion mechanically before it counts.

## The idea

### The view

- three panes: **ours** (base branch) | **result** | **theirs** (head), whole files, synced
  scrolling, in the look of the Split diff view; a **base** pane can be shown on demand
- each change is a band at its place, coloured by kind (one side changed, both changed:
  conflict, already resolved), linked to the result by a connector in the gutter
- per conflict, in the gutter and on keys: take ours, take theirs, **take both** (ours first or
  theirs first), and the suggestion if there is one; each band shows what was taken
- the result pane is editable text, saved to the file in the merge worktree; `]c` / `[c` go to the
  next and previous conflict, the file list stays a narrow column (or a picker)
- a file is added when no conflict in it is left open (the existing add, with its marker check)

### Auto-resolve, in tiers

1. **Safe**: what needs no judgment, done when the merge starts: hunks only one side changed,
   both sides made the same change, and with zdiff3 the shared lines trimmed. Shown as resolved
   bands, undoable.
2. **Structural**: a syntax-aware merge (Mergiraf, where it knows the language) proposes a
   result for each conflict, typically "both": two additions kept side by side.
3. **Assisted**: a model proposes a combination for what is left, with a one-line reason.

Tiers 2 and 3 are suggestions: shown in the result pane marked as such, accepted per conflict or
per file. Before a file counts as resolved, a check runs: it parses (and `dart analyze` for Dart),
and the merge commit's tests run in the merge worktree (the Commit step of
`ops-merge-finish-split`).

## Use cases

- **Both added**: main added `fetchRemotes`, the PR added `mergeBeside` in the same spot of
  `session.dart`. Tier 1 cannot, tier 2 keeps both getters; I see the band marked "suggested:
  both", read it, accept with Enter.
- **Both changed one line**: `interactiveProbeVersion = 4` against `= 2`. No tier can know; the
  band is a conflict, I take ours, or type `5` in the result.
- **A big file, few conflicts**: I press `]c` from conflict to conflict; everything else is
  resolved bands I scroll past.

## Decided (the user, 2026-12-10)

- the result pane is editable, saved to the file in the merge worktree
- all three tiers are on by default; tiers 2 and 3 stay suggestions to accept
- auto commit: Ops waits for Commit; an "auto commit" checkbox commits on its own when every
  conflict is resolved and the checks pass (on `merge/<head>`, never into base); the box is
  reset to off at every start of Ops
- the base pane is shown on demand (a button and a key)
- tier 3 runs as an agent session (an agent like Claude Code gets the conflict and proposes),
  not a model called by Ops itself

## Open questions

- how Ops hands a conflict to an agent session and gets the proposal back (a file in the merge
  worktree, a task, the agent's own tools)
- tier 2 without Dart support in Mergiraf: wait for it, or Dart only from tiers 1 and 3

## Technical notes

- Conflict style `zdiff3` for the merge worktree (`-c merge.conflictStyle=zdiff3`); the hunk
  parser already reads the base section (`_isBase`).
- The three texts per file come from the index stages (`git show :1:f`, `:2:f`, `:3:f`); the result
  is the worktree file. A diff of each side against the result gives the bands.
- Mergiraf as an optional tool: run `mergiraf merge` per file on the three stages; absent, tier 2
  is off and Settings says why.
- The view is a sibling under `lib/ui/merge/`, not more lines in the giants; the state in
  `lib/state/`, testable without widgets.

## Sources

- VS Code merge conflicts: https://code.visualstudio.com/docs/sourcecontrol/merge-conflicts
- JetBrains resolve conflicts: https://www.jetbrains.com/help/idea/resolve-conflicts.html
- Mergiraf: https://mergiraf-docs.statichost.eu/print.html ; LWN on the kernel run:
  https://lwn.net/Articles/1044866/
- Merge-Bench: https://arxiv.org/pdf/2605.25890 ; Java LLM-as-judge:
  https://arxiv.org/pdf/2607.27674 ; ConGra: https://arxiv.org/html/2409.14121v1
