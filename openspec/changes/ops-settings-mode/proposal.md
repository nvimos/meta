# a settings page for Ops, opened with Ctrl+comma

Status: Open proposal, not decided, not to be implemented yet. There is no backlog task yet; one gets
made if we go ahead.

Note (2026-11-30): Ops has a Settings mode with tabs now. Not built: deleting the branch after a
merge, and Ctrl+comma.

## Why

Ops has a few behaviors that are a matter of taste, and today each one is either hard-wired or hidden in
a small toggle somewhere in a view. The diff's wrap and hunk headers are remembered in a state file I
never see. "New Neovim per directory" is a switch inside the Directories mode. There is no one place
where I can look at what Ops will do and change it.

The one that made me ask is the end of a merge. When I merge a finished pull request branch into
`main`, the branch is merged and stays. Most of the time I want it gone: it is done, its work is in
`main`, and a list of old branches only makes the pickers longer. Today I delete it by hand afterwards.
Some days I want to keep it, so it must be a choice, not a new rule.

So the proposal is a settings page, and the branch cleanup is its first setting. The page should be
small and quiet. It is not something I look at every day, so it takes no room in the rail until I ask
for it.

## The idea

A mode of its own, Settings, like Directories or Help, showing one page of settings.

- **How it opens.** With Ctrl+comma, from anywhere, also while I type in a field. Pressing it again
  leaves the page and returns to the mode I came from. This is the usual key for settings in editors
  and desktop apps, so I do not have to learn it.
- **Not in the rail by default.** Ctrl+comma may be the only way in. A row of icons that I use
  rarely should not get a permanent slot next to Pull request and Changes. Whether the rail can show
  an icon for it (an option on the page itself, or a right click on the rail) is an open question.
- **It works without a connection**, like Help, since most settings are about the app, not about
  Neovim.
- **One setting per row.** A check box, its label, and a line under it that says what it does. A click
  on the label does what the box does. The box shows a check mark when the setting is on. A change
  applies at once; there is no Save button.
- **They are remembered** the way the diff's wrap is: in `%APPDATA%\nvimos\state.json`, through the
  existing `Prefs`. Settings are per user, not per repository.

### First setting: delete the branch after a successful merge

"Delete the branch after a successful merge". Off by default, so Ops behaves as it does now until I
turn it on.

When it is on, and a merge of a pull request branch succeeds, Ops deletes that local branch right
after, and the branch pickers and the list drop it. Three rules keep it safe:

- it uses the safe delete (`git branch -d`, never `-D`): git refuses to delete a branch that is not
  fully merged, so a branch with unmerged work can never be lost this way
- it only touches the local branch. Ops does no push and talks to no remote on its own, so a copy on a
  remote is left alone (I decide about that myself)
- a branch that is checked out somewhere (the main checkout, or a worktree) cannot be deleted by git.
  Ops leaves it, says so in the note that already reports the merge, and the merge stays done

## Use cases

Each case is from where I sit: what I do, what I see, and which part of the idea handles it. The
project is `webshop`; `feature/api-integration` is a finished branch, and `main` is where it goes.

### Turning the cleanup on

I am in the Pull request mode and remember that I am tired of deleting branches. I press Ctrl+comma. The
Settings page opens over the view I was in, with one row: a box, "Delete the branch after a successful
merge", and the line "Only the local branch, and only when git says it is fully merged." I click the
text; the box gets a check mark. I press Ctrl+comma again and I am back in the Pull request mode,
on the same file, as I left it.

### A merge with the setting on

With the cleanup on, I merge `feature/api-integration` into `main`. The merge goes through. The note
says "Merged feature/api-integration into main" and, because the branch is gone, adds "branch deleted".
The base and head pickers no longer offer it.

### A merge with the setting off

Nothing changes from today. The branch stays, and I delete it when I feel like it.

### The branch is still in use

The same merge, but `feature/api-integration` is checked out in a worktree where an agent is still
working. Git refuses to delete it. The merge is done; the note says the branch was kept because it is
checked out in `C:\...\worktree`. Nothing is lost and nothing is half done.

### I look for the page

I never remember the key. Help lists every key, so Ctrl+comma is there. The page's own title says
"Settings, Ctrl+, to close".

## How it works

### The mode

A new mode next to the others in the shell, a `SettingsView` that is a page with named handlers, and a
`SettingsState` (a `ChangeNotifier` under `lib/state/`) that reads and writes the flags through
`Prefs`, so tests can drive it without widgets. The rows come from a list of setting definitions
(key, label, explanation, default), not from hand-built widgets, so the next setting is one entry
in a list.

The shell owns the key, because it is app-wide like Ctrl+B. It remembers the mode that was shown and
goes back to it on the second press or on Esc. Plain keys are ignored while a text field has the focus,
but a chord with Ctrl is not plain, so Ctrl+comma works there as well.

Rows are a list pane, so the usual motion rules apply: Up / Down and `j` / `k` move between rows,
Space toggles the focused row.

### The setting

The merge already runs in the Pull request state (and, if "merge beside the checkout" goes ahead, in the
merge folder). After a merge that reports success, if the flag is on, the state asks the backend to
delete the head branch with the safe delete and then reloads the branch lists. The result, deleted or
kept with git's reason, goes into the note that reports the merge.

The backend gets one call for the delete, which refuses the base branch, a branch that is not merged and
a branch that is checked out, and returns git's own words when it refuses.

### The rail

The rail shows its icons from a list of modes. The Settings mode is in that list but hidden unless an
option says to show it; while it is hidden, it is reached only by the key. The debug bar names the
focus of the page ("Settings list") like every other pane.

## Open questions

- Whether the icon can be shown in the rail at all, and where: first (it is a place people look for
  settings) or last, after Help. The decision so far is only that it is not there by default.
- Whether Esc also leaves the page, or only Ctrl+comma. Esc already means "leave" in the filters, so
  I lean toward both.
- Whether the page opens over the current mode, with that mode kept alive underneath, or replaces it
  like any other mode. The first is lighter, but it makes the page a kind of dialog, and I said a
  separate mode.
- Which existing toggles move to the page: "New Neovim per directory", the diff's wrap, the hunk
  headers. They could stay where they are and also be shown here, but one place per setting is cleaner.
- Whether the remote branch should ever be an option ("also on origin"). It would be the first thing in
  Ops that pushes, so it is a separate decision, and my stance is no.
- Whether the cleanup also applies to a merge done outside Ops (in Neovim, on a terminal). Ops would
  only notice it afterwards, as a branch that is merged. That is a different feature: a "delete merged
  branches" action on the branch list.

## Impact

- `nvimos-poc-frontend`: a new mode and view, `SettingsState` and a settings list under `lib/state/`,
  the shell's key and the rail's hidden entry, the Pull request state's merge step, `keyTable` in
  `help_view.dart`, PLAN.md (a Settings mode section, the Keys table, the rail list), tests for the
  state (flags are kept, defaults), the key (opens, returns, works while typing) and the merge with the
  flag on and off
- `nvimos-poc-backend`: one call that deletes a merged local branch safely
- no change to the repository's remotes
