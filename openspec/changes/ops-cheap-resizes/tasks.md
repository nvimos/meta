# Tasks

## 1. Build

- [x] 1.1 Help: cache the split by column count and the column tree by (count, query), so a
  width change in the same structure lays out and does not rebuild the key rows
- [x] 1.2 Help: a `UiTiming` span (`help.resize`), and the rule in CLAUDE.md and PLAN.md
- [x] 1.3 Help: freeze the table on a width change; scale it uniformly to the new width; reflow
  150 ms after the last change; one-line descriptions while resizing, wrapping at rest
- [x] 1.4 Help: 360 px columns, a 250 px floor, and clip the right edge below it (no setting)
- [x] 1.5 keep-alive stack in the shell: hidden modes keep state and scroll but are not laid out.
  **Tried and reverted 2026-11-20**: a hidden mode that changed (a load, a notice) was left dirty,
  and the semantics pass then logged `!semantics.parentDataDirty` /
  `!childSemantics.renderObject._needsLayout` in a storm; it also changed when layout-built content
  (a filter field) appeared on a mode switch. Needs a design where a dirty hidden subtree lays
  itself out, or leaves the render tree, without losing its state.
  **Done 2026-12-04** (`ShownStack`, ops `b0ddca7`): each child is laid out once as its own
  relayout boundary; a hidden one then keeps its constraints and lays itself out only when it
  changes, at its old size, so it is never left dirty; the shown one gets the new size
- [x] 1.6 hidden panes that are still built use the same primitive; checked: Add and Ignore builds
  one of its two side panes at a time, so there is nothing to skip today (2026-12-04: still true,
  nothing to do)
- [x] 1.7 Pull request and Changes sidebar: anchor the drag on the pointer; only the pane listens
  to the width (2026-11-20, `lib/ui/resizable_pane.dart`: the width is the pane's own state, not
  a `ValueNotifier`, so a drag rebuilds the pane's row only; `test/resizable_pane_test.dart`)

## 2. Verify

- [x] 2.1 Help: a widget test starts a drag (one compact rebuild), checks that the next drag frame
  keeps the same `RichText` instances, and that the reflow restores wrapping
- [x] 2.2 Help: a width change keeps the old table until 150 ms, then reflows; a column is never
  below 250 px; the overflow is clipped
- [x] 2.3 keep-alive stack: a hidden mode does not lay out on a resize (a counting child), and a
  shown mode lays out once; selection and scroll survive a switch (`test/shown_stack_test.dart`;
  `test/shell_resize_test.dart`: hidden modes that load, resizes and switches with semantics on,
  no assertions, and a gate on layout calls per width change)
- [ ] 2.4 in the app: resize the window in Help and drag both sidebars; the edge follows the
  pointer, Help scales and snaps, and the content does not flicker
- [x] 2.5 measure again and record the before and after in the tasks (2026-12-04, per width
  change, files fixture, debug widget test: Help 157 → 17 ms, Changes 121 → 40 ms, Tasks 97 → 39 ms;
  layout calls ~4,500 → 120-370; the table is in TASK-198's notes)
