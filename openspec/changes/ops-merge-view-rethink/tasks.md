# Tasks

## 1. The stuck resolution

- [ ] 1.1 a widget test: a file with two conflicts, take both on each (ours first, theirs first),
      no markers left: after save add is enabled, and commit and finish with it (the pure path
      passes today)
- [ ] 1.2 add/save state: a disabled one says why, naming the file and the marker line or the failed save
- [ ] 1.3 a pending save is awaited by add (and by commit); switching file or closing the view writes it;
      an edit after add is re-added or refused (today: immediate add fails on markers; a post-add
      edit leaves `MM a.txt` and finish refuses after committing)
- [ ] 1.4 one marker rule for the view, the backend and the rerere reading; a literal-marker file
      can be added by the decided rule and is not read as conflicted outside the view (today:
      add refuses at the marker line; `resolvedOutside` stays false)
- [ ] 1.5 pin with a test that the auto-focus survives an error and Retry (already works today;
      Flutter defers the focus request until the `Focus` attaches; the suspect was refuted)
- [ ] 1.6 the whole-file editor's last edit is written on close or switch, and a failed save is shown
      (today: lost on close before the delay; `error` is hidden while chunks or the outside editor show)

## 2. The overflow

- [ ] 2.1 read `PR-merge-view-layout` (TASK-418) first and take what it fixed (read 2026-12-21:
      `MergeTextField` clips like the sides and actions are in a `Row`; its three tests pass on the
      branch; local `main` has merged it, `main1` has not)
- [ ] 2.2 a widget test at a narrow width, both sides adding long lines and a taken label: no
      overflow exception, the action row fits, each row at least as tall as its field (today on
      the branch: `RenderFlex` overflow at widths 200-800; on `main1`: no exception, field wraps,
      action row overflows its cell)
- [ ] 2.3 fix what the test names: the result cell's action row (`both, ours first ` + four icons
      is 263 px) must shrink, wrap, move the label or go behind a menu beside the field

## 3. One file in the middle

- [ ] 3.1 decide: one editor for the whole result, or the chunk fields made to read as one
- [ ] 3.2 the bands and the buttons stay anchored to their chunk in the one text
- [ ] 3.3 a widget test: the cursor crosses a chunk boundary, and the open count follows the text

## 4. The look, the buttons and the keys

- [ ] 4.1 a pass with the user over the look: colours, bands, headers, the tool bar
- [ ] 4.2 the buttons and their names; what a disabled one says
- [ ] 4.3 the keys, written into `plan-md/pull-request.md`
- [ ] 4.4 tighten `ops-merge-view-trials` to the settled view
- [ ] 4.5 a window case for the settled merge view (`verify-merge-view-*`)
