Only if the proposal is accepted.

## Build

- [ ] 1.1 Decide the open questions: unit (commits or branches), mode or view, derived or recorded parent
- [ ] 1.2 Backend: find the stack of a branch (pieces in order, parent, ahead/behind, status)
- [ ] 1.3 Backend: restack (`rebase --update-refs` / `--onto`), stopping with `rebase --abort` on a conflict
- [ ] 1.4 Backend: fixup a lower piece, create a piece on top, merge the bottom piece and restack the rest
- [ ] 1.5 Backend: reorder, split, fold, move and drop a piece
- [ ] 1.6 Frontend: stack state in a `ChangeNotifier`, with `UiTiming` spans
- [ ] 1.7 Frontend: the stack view (list of pieces, diff against the parent, current piece lit) and its keys
- [ ] 1.8 Changes mode: commit onto the top, fixup a lower piece
- [ ] 1.9 Add the keys to `keyTable`, the debug bar roles and `PLAN.md`

## Verify

- [ ] 2.1 A stack of three branches shows each piece's diff against its parent
- [ ] 2.2 Fixing the bottom piece restacks the two above it, and their branch names stay
- [ ] 2.3 A conflict while restacking leaves every branch where it was and shows the error
- [ ] 2.4 Merging the bottom piece leaves the rest based on `main`
- [ ] 2.5 Tests clean up their repos, and the `nvimos_*` folder count in `%TEMP%` is the same before and after
