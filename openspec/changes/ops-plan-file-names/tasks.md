# Tasks

Proposal: `ops-plan-file-names`. Backlog: TASK-307. Start only after the pending `PR-*` merges of
Ops are in.

## 1. Before

- [ ] 1.1 every `PR-*` branch that touches `plan-md/` is merged or dropped
- [ ] 1.2 count the references again (`git grep` in Ops and nvimos-meta)

## 2. Move and split

- [ ] 2.1 renames with `git mv` (`keys`, `style`, `architecture`, `testing`, `decisions`,
  `app-icon`, `repos`)
- [ ] 2.2 `window.md` into `ui-window` and its three bars
- [ ] 2.3 `pull-request.md` and `changes.md`: the diff views into `ui-shared-diff-views.md`, the
  merge flow, the branch switcher and the commit into their own files
- [ ] 2.4 `history.md` into the mode file and its four sub views
- [ ] 2.5 `tasks.md` into `ui-mode-tasks.md` and `data-backlog-openspec.md`
- [ ] 2.6 `add-and-ignore.md` and `settings.md` (the dialog and panes; where values are saved)
- [ ] 2.7 Log and Help: a file each only where text belongs there

## 3. References

- [ ] 3.1 `PLAN.md` index table in the rail's default order, and every link
- [ ] 3.2 `CLAUDE.md`, `README.md`, `Makefile`, the `update-plan` skills, the code comments
- [ ] 3.3 `test/key_drift_test.dart` reads `input-keys.md`
- [ ] 3.4 open tasks and changes in nvimos-meta

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] no old file name left outside archived records (`git grep`)
- [ ] every `plan-md/` link resolves
- [ ] `test/key_drift_test.dart` passes, `make analyze` clean
- [ ] the user reads the new file list and finds a rule by its name
