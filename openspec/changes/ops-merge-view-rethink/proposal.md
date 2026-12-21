# The merge view, rethought: a stuck resolution, an overflowing frame, and a middle that is not one file

Status: Approved (Project Director, 2026-12-21), for Q1 2027.

## Why

The merge view is the conflict layout of Pull request and Changes: ours | result | theirs, a band
per chunk, take buttons, an editable result. Its look, buttons and keys are **not settled**
(`plan-md/pull-request.md:114`: "its look, buttons and keys may still change"), so changing them is
open by design, and this proposal is the place to do it (the user, 2026-12-21).

Three things came up in use, and the first one stopped the merge:

1. **It got stuck.** A conflict was resolved in the UI - every part edited, the take-both buttons
   used in both orders - and then the file could be neither saved nor added, so the conflict could
   not be resolved at all.
2. **It overflows.** When both sides add lines, the middle result column's frame overflows the
   window.
3. **The middle is not one file.** It is several panels per chunk, so it reads as several splits
   glued together, not as one file with one continuous text.

The first is a blocker; the other two are why the view feels wrong even when it works. The trial
rounds (`ops-merge-view-trials`) can be tightened once the view is settled.

## What happens today

Reproduced 2026-12-21 in a temp worktree at `9ec2cf7` with real git and headless state and
widget tests (not kept).

### 1. A conflict resolved in the view that can be neither saved nor added

First-hand (the user, 2026-12-21): the merge view of a conflicted file; every part edited; take both,
ours first, and take both, theirs first; then the file could not be saved and could not be added.

What the code shows and what the reproduction found:

- **add follows git, not the view.** The file list's add button is shown while the file is in git's
  unmerged list and hidden once it is not: `resolved = !conflict.unresolved.contains(file)`,
  `onAdd: resolved ? null : ...` (`lib/ui/conflict_view.dart:247-253`). The view's own count of open
  conflicts (`MergeViewState.openCount`, `lib/state/merge_view.dart:142-143`) is never asked.
  Commit and finish are disabled while anything is unresolved (`lib/ui/conflict_view.dart:184-195`).
- **there is no save button.** The result is written 400 ms after the last change
  (`lib/state/merge_view.dart:222-226`, `save()` at 228-238), when the file is closed (279-284), and
  by auto commit, which awaits the save before it adds (`lib/ui/merge/merge_panes.dart:95-104`). The
  file list's add does not: it acts on what is on disk at that moment (`lib/ui/conflict_view.dart:253`).
  Confirmed: a file with two conflicts, take both ours-first on one and theirs-first on the other,
  gives the right text and `openCount == 0`, but an add clicked at once fails with
  `a.txt still has a conflict marker at line 2 (<<<<<<< HEAD)` because the 400 ms save has not run;
  after `save()` add, commit and into succeed. The pure take-both path is not stuck once saved.
- **an edit after add dirties the folder.** Confirmed: after save and add, another edit saves to the
  worktree while the index keeps the old text (`MM a.txt`); `finish` commits the staged old text and
  then `into()` refuses with "uncommitted changes in the merge folder", leaving the worktree and a
  committed merge.
- **add refuses any marker-looking line.** `lib/local/merge_beside.dart:662-671` reads the file and
  throws on a line matching the pattern at :40 (`<<<<<<<`, `>>>>>>>`, `=======` alone, `|||||||`).
  The view decides "open" with a second copy of that rule (`lib/state/merge_chunks.dart:269-270`),
  over the lines it holds in state, not over the file; the two differ slightly (`|||||||x` is a
  marker to the view, not to the backend). Confirmed with the literal-markers fixture: the resolved
  file is refused at line 2 (`<<<<<<< HEAD`). The view's `hasMarkers(result)` also treats a file
  resolved outside with literal marker lines as still conflicted: `resolvedOutside` stays false and
  `openCount == 1`. The rerere reading shares `_hasMarkers` (`lib/local/merge_beside.dart:490-505`),
  so it cannot tell a literal marker from a real one either.
- **a typed edit with a marker-looking line is marked open, and the base is shown instead.** An edit
  whose text still has a marker becomes `Resolved.open` again (`lib/state/merge_view.dart:188-192`);
  an open conflict's column shows the chunk's base lines (`:145-151`); the pane writes that shown
  text back into the field (`lib/ui/merge/merge_panes.dart:86-89`). Confirmed in state: editing a
  chunk to `typed\n=======\nline` leaves `how == open`, `shownLines` the base, and `lines` the typed
  text that `text` saves.
- **a failed save is silent.** Its error goes into `MergeViewState.error`
  (`lib/state/merge_view.dart:232-237`), but the merge view only shows an error when there are no
  chunks at all (`lib/ui/merge/merge_panes.dart:155`). From the code; not widget-tested.
- **the last edit of a file resolved outside the view can be lost.** Such a file gets a whole-file
  editor, and `save()` does nothing for it (`lib/state/merge_view.dart:231`); the editor writes on
  its own timer (`:241-245`). Closing the file cancels that timer and, because `resolvedOutside` is
  set, writes nothing (`:279-284`). Confirmed in state: `editOutside` then `dispose` before the
  delay writes nothing; left open it writes.
- **the auto-focus was suspected and is refuted.** `_tookKeys` is set before the post-frame focus
  request (`lib/ui/merge/merge_panes.dart:74-85`), but a widget test shows the merge view's
  `FocusNode` has focus after an error and Retry: Flutter defers `requestFocus` on an unattached
  node (`_requestFocusWhenReparented`) and applies it when the `Focus` attaches.

The take-both path itself was not the stuck state: the observable failures are the pending save that
add does not wait for (and post-add edits), literal markers blocking add and defeating
`resolvedOutside`, typed marker lines hiding the text, and the whole-file editor losing a quick
close edit. Which of these the reported case was is not certain; the pending-save add refusal and
literal markers fit best. The order is unguarded: add can stage a file while a save for a newer edit
is still pending, the save then writes after it (or is dropped when the file closes), and the merge
folder can be left dirty or marked again after git already counted it resolved - `into()` then
refuses with "uncommitted changes in the merge folder" (`lib/local/merge_beside.dart:734-737`), and
the commit's marker check reads the worktree file (`:687`, `:691-700`).

### 2. The middle frame overflows the window

First-hand (the user, 2026-12-21): when both sides add lines, the middle result column's frame
overflows the window.

What the code shows:

- a row's height is a line count times 18: `rowLines` counts the shown result, ours, theirs and the
  base (`lib/state/merge_view.dart:154-160`), the list uses it as the item extent
  (`lib/ui/merge/merge_panes.dart:185`), and `mergeLineHeight` is 18 (`lib/ui/merge/merge_rows.dart:10`).
- the side panes draw one line per line, clipped and unwrapped (`lib/ui/merge/merge_rows.dart:84`),
  but the result is a `TextField` with `maxLines: null` and default wrapping (`:145-152`): a long line
  becomes two or three visual lines inside a row measured for one.
- the result's action icons are `Positioned` over the field (`lib/ui/merge/merge_rows.dart:143-154`):
  they take no width from it and can cover it.
- TASK-418 ("panes line up, head follows the merge, side panels give the width back", Needs Test) is
  this same area. Its work is on `PR-merge-view-layout` (`cb28f0b`, `7b5a4bf`), merged into local
  `main` as `d234512` but not into `main1` (the `9ec2cf7` checkout read here);
  `test/merge_view_layout_test.dart` exists on that branch (three tests, all passing there) and is
  not in the `main1` checkout.
- `cb28f0b` changes the result cell to a `Row` of `MergeTextField` (laid out at its own width and
  clipped like the sides) and `_ResultActions`, so a long line no longer wraps and the buttons no
  longer sit over the text. Its tests cover a long line, a multi-line chunk, and an open conflict's
  band and buttons.
- Reproduced at `9ec2cf7` (`main1`): a headless row at widths 250-900 with both sides adding long
  lines and take both taken throws no `RenderFlex` exception; the result `TextField` wraps inside its
  60.7 px cell (height 72 = row height), and the 263.3 px action `Row` (`both, ours first ` 191.3 px
  plus four icons) is `Positioned` outside the 66.7 px cell (it overlaps and clips, no exception).
- Reproduced on `PR-merge-view-layout`: the same row throws `RenderFlex overflowed by 219 pixels on
  the right` at width 200 (cell 50), 203 at 250, 186 at 300, 153 at 400, 86 at 600, 19 at 800 (the
  test surface caps 900 to 800): the result cell's new `Row` cannot fit the 263.3 px action row
  beside the field. The branch's three tests use no taken label at a narrow width, so they miss it.
- So the layout branch fixes wrapping and the band/buttons overlap, but still overflows in the
  reported both-sides-add case once a take-both label shows. On `main1` the headless row shows no
  `RenderFlex` exception; the field wraps inside its cell and the `Positioned` action row extends
  outside it, so the user's overflow is not reproduced as a `RenderFlex` error there.

### 3. The middle is several panels, not one file

- the result is one `MergeResultCell` per chunk (`lib/ui/merge/merge_rows.dart:130-158`), each with
  its own `TextField` (one controller per chunk, `lib/ui/merge/merge_panes.dart:47`, `:106-107`), its
  own band, padding and icons; the list is chunk by chunk (`:182-191`).
- so the middle of a file is N fields stacked: the cursor cannot go from one chunk into the next, a
  selection cannot cross a chunk, and the bands and gaps make it read as N splits glued together.
- the state is per chunk too: `results`, each with its lines and how they were resolved
  (`lib/state/merge_view.dart:66`, `:136-140`). One text for the whole file would make either the
  text the source of truth (each chunk's resolution read from it) or a view that maps edits back
  onto the chunks. `PR-merge-view-layout` keeps one `MergeResultCell` per chunk; it does not do
  this part.

## What it should do

- **once every conflict is resolved (no markers left), add is enabled**, and add waits for the
  pending save or refuses naming the pending write.
- **a disabled save or add always says why**, in a line or a tooltip: which file, which marker line,
  which save failed.
- **a pending save is never lost**: add, switching file, closing the view and committing wait for it
  or refuse with the reason; an edit after add is re-added or refused.
- **one marker rule** for the view, the backend and the rerere reading, and a file whose content is
  a marker by accident can still be added once the user is told, and is not mistaken for an
  unresolved or conflicted file outside the view.
- **no overflow at any window width**; both sides adding long lines is a normal case, including a
  taken label and the action buttons beside the field.
- **the middle reads as one file**: one continuous text, one cursor, one selection, the bands behind
  the lines, the chunk buttons anchored to their band.
- **the look, the buttons and the keys are decided in one pass**, written into
  `plan-md/pull-request.md`, and `ops-merge-view-trials` tightened to the settled view after.

## Open questions

- What does "resolved" mean for add: the view's open count, git's index, or both (add enabled when
  they agree, and a line saying which one disagrees)?
- A file with literal marker lines: add it with a warning, with a confirm, or never (a fixture could
  be added another way)?
- One editor for the whole result, or the per-chunk fields kept but made to read as one (no gaps, a
  shared scroll, a cursor that moves on)? The state is per chunk, so the single editor is the bigger
  change - and the one that meets "one file".
- Does the save stay a debounce, or does it get a state ("saved", "unsaved", "failed: ...") that the
  add button reads?
- When a typed line looks like a marker: show what was typed and mark it open, or keep the base and
  say the text is held? The current rule does the first and shows the second.
- At a narrow width, should the taken label (`both, ours first`) shorten, wrap, move to the band, or
  hide behind a menu so the action row fits beside the field?
- Is the whole-file editor for a file resolved outside the view still wanted, or is that nvim's job?
- Which keys survive? Alt+Left/Right, Alt+Down/Up, Alt+C, `]c`/`[c` and `zb` are in
  `plan-md/pull-request.md:116-125`.
- What does "tightening the trials" mean: the fixtures stay, the window cases shrink to the settled
  keys and buttons?

## Tests this would need

- a widget test: a file with two conflicts, take both on one (ours first) and take both on the other
  (theirs first), no markers left - after save the file's add is enabled, and commit and finish with
  it (the pure path passes today; the immediate-add race is below).
- a widget/state test: take both and click add before the debounce fires - add waits for the save
  and succeeds (today: refused with "still has a conflict marker at line 2"); an edit after add
  either re-adds or is refused (today: leaves `MM a.txt` and finish refuses).
- a widget test: typing a line that looks like a marker (exactly `=======`) marks the chunk open and
  shows what was typed (or says why not), and add explains its refusal (today: open, base shown,
  typed text kept).
- a state test: an edit made just before switching files (or closing) is written; add awaits the
  pending save; a failed save is shown; the whole-file editor's edit is not lost on close (today:
  lost before the delay).
- a widget test at a narrow width with both sides adding long lines and a taken label: no overflow
  exception, the action row fits, and each row's height is at least its field's (today on
  `PR-merge-view-layout`: `RenderFlex` overflow at widths 200-800; on `main1`: no exception, field
  wraps, action row overflows its cell).
- a widget test: one result field for the whole file - the cursor crosses a chunk boundary, and the
  chunks' open count follows the text.
- a backend test: a file with a literal marker line can be added, by the rule decided above (today:
  refused at line 2; `resolvedOutside` stays false for it).

## Recommendation

Fix the stuck state first: it is the one that stops work, and its tests are small. Start with the
pending save (add waits for it), then the marker rule and the whole-file editor. Land the TASK-418
layout branch after fixing its narrow action-row overflow, then decide the one-file layout, because
it decides the widget tree that the look is fixed in. Then the look, buttons and keys pass, with the
trials tightened after it. Until the layout question is answered, do not polish the per-chunk cells.
