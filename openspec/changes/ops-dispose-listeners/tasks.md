# Tasks

## 1. Build

- [ ] 1.1 `TasksView.dispose` removes its `selection` and `autoStatus` listeners before
  `browser.dispose()`, and before the workspace can dispose `autoStatus`
- [ ] 1.2 the shell removes `_onRailChanged` before disposing the rail, and does not dispose the
  workspace or the rail while a mode view is still subscribed
- [ ] 1.3 any other mode view that listens to the workspace or the rail unsubscribes in its own
  dispose

## 2. Acceptance

No hands-on checks. The user asked not to try these in the app.

- [ ] 2.1 a widget test mounts the shell with a connected repo, opens Tasks, disposes the shell, and
  does not throw `disposed with active listeners`
- [ ] 2.2 the same test without ever opening Tasks also disposes cleanly
- [ ] 2.3 switching modes in that test does not dispose the views or drop their subscriptions early
