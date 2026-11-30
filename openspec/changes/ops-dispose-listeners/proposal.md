# closing the app does not dispose a notifier that is still being listened to

Tags: improve-grok47-nov-28
Status: To Do, for TASK-231.

## Why

When I close Ops with a repo connected, the shell tears down the rail and the workspace while the
mode views are still on screen. Those views are still listening. The workspace then disposes a
notifier the Tasks view is subscribed to, and the Tasks view, as it goes, disposes the selection
notifier while its own listener is still attached.

In a debug build that is the assertion `ChangeNotifier was disposed with active listeners`, on
every close. It is not a red herring. A listener that runs after its notifier is gone is a use
after dispose, and the assertion is the only thing that says so. A release build swallows it, so
the close looks fine while the order stays wrong.

## The idea

A notifier is disposed only after the widgets that listen to it have stopped listening. The views
leave first, then the things they were watching. Nothing in what I see changes: the window still
closes, the modes still stay mounted while I am using the app, and a hot reload still gets a
fresh browser.

In short: close unsubscribes, then disposes. The debug assertion on close goes away because the
order is right, not because the assertion is ignored.

## Use cases

I have `webshop` connected. The Tasks mode has been opened once in this session, so its view is
alive even if I am looking at Changes. The rail is showing.

### I close the window

Today, in a debug build, the close throws `disposed with active listeners` from the rail, from
`autoStatus`, or from the task selection. The window still goes, but the assertion has fired.
With this change the close is quiet. The Tasks view drops its listeners, then the workspace and
the rail are disposed.

### I never opened Tasks

I connected and stayed on Changes. Closing still disposes the workspace. There is no Tasks
listener to detach. The close stays quiet, as it should.

### I am still using the app

Switching modes does not dispose the views. They stay mounted, and they stay subscribed. Only
the close changes order.

## How the tree is torn down

`Shell.dispose` in `lib/ui/shell.dart` disposes `_rail` and `_ws` before `super.dispose()`. The
`IndexedStack` keeps every mode mounted, so `TasksView` is still listening: `_onRailChanged` on
the rail (added in the shell, never removed), `ws.autoStatus` from `tasks_view.dart`, and
`browser.selection` via `_onSelection`. `Workspace.dispose` disposes `autoStatus` while that
listener remains. `TasksView.dispose` then calls `browser.dispose()`, which disposes `selection`
with `_onSelection` still attached.

The fix removes the listeners first. `TasksView.dispose` removes `_onSelection` and the
`autoStatus` listener before `browser.dispose()` and before the workspace goes. The shell removes
`_onRailChanged` before disposing the rail, and disposes the workspace only after the mode views
have been disposed (`super.dispose()` first, then the models), or the views are told to detach
before the models are disposed. A widget test pumps a shell with a connected repo, disposes it,
and expects no assertion.

## Impact

`Shell.dispose`, `TasksView.dispose`, and any other mode view that subscribes to the workspace or
the rail and does not unsubscribe. No change to how a mode behaves while the app is open.

## Open questions

None. Unsubscribing before dispose is the rule. Ignoring the assertion would hide the next
listener that is added and forgotten.
