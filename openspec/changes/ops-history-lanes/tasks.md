# Tasks

## Build

- [x] 1 `buildLanes` (`lib/state/history_lanes.dart`): columns in depth-first order, tiers, parents; unit tests
- [x] 2 the Lanes view (`lib/ui/history/lanes_view.dart`): blocks and the bar lines
- [x] 3 the view button, the key `L`, Esc and `u`, the title and reload; a widget test
- [x] 4 the key table, `plan-md/keys.md` and `plan-md/history.md`
- [x] 5 the view bar drops the label of a button with no room for it

## Checks

- [x] 6 a test that no line crosses another (no block of a parent's tier stands under its bar)
- [ ] 7 hands-on: open Lanes on a repository with stacked branches and read it (the look is unseen)
- [ ] 8 the open questions of the proposal answered
- [x] 9 the Worktrees view (`T`): a table of pill and folder, selectable text, rows are buttons that open the worktree, the open one marked as in Repos
- [x] 10 the view bar lights the shown sub view; `v` steps through the views
- [x] 11 Detach worktree on a lane pill, asking first when it holds uncommitted work; both backends, real-git tests
- [x] 12 the notice for a branch another worktree holds offers Switch to that worktree
- [ ] 13 hands-on: switch worktree from the table, detach one with changes, click the notice button (unseen)
