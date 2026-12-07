# ops: git hooks, said once, and allowed per project

Tags: ops, security, git, settings
Status: Open proposal (backlog TASK-279, milestone Q1 2027)

## Why

In local mode Ops runs no git hooks (TASK-205, `ops-security-posture`). A repository that has hooks
gets a notice: "Ops does not run git hooks (post-checkout, post-commit, post-merge, pre-push); to run
them, commit in Neovim or a terminal". The notice comes back after every start of the app, it does
not say why the hooks are skipped, and there is no way to say "this repository is mine, run them".

## What changes

### The wording

The notice says: **Git hooks skipped for security reasons**, with the hook names after it. The
details keep the hooks folder and how to run them (Settings, or commit in Neovim or a terminal).

### Said once per repository

- The first time the notice is shown for a repository, that is recorded. It is not shown again, also
  after a restart.
- If the record is gone (the entry or the whole file deleted), the notice is shown again.

### Its own state file

`%APPDATA%/nvimos/hooks.json`, apart from `state.json`, one entry per repository:

```json
{
  "version": 1,
  "noticeForNewRepos": true,
  "repos": {
    "c:/users/mara/ws/acme": { "noticeShown": "2027-01-12T09:14:00", "runHooks": false }
  }
}
```

A missing file, an unreadable file or an unknown entry means: hooks off, notice not yet shown.
Nothing in this file can ever be read from inside a repository.

### Settings

On the Git tab:

- **Tell me when a new repository's hooks are skipped** (on by default). Off: no notice for
  repositories without a record; the record is still made.
- **Run git hooks in this repository** (off by default), for the open repository, with the hooks
  folder and the hook names under it.
- A list of the repositories with a record, each with its two states and **Forget** (which removes
  the entry, so the notice comes back and hooks are off).

## Use cases

- Mara opens `acme`, which has a `pre-commit`, and commits. She sees "Git hooks skipped for security
  reasons (pre-commit)". Tomorrow she commits again and sees nothing.
- `acme` is her own project and she wants its linter. In Settings, Git, she turns on **Run git hooks
  in this repository**, reads what will run, and confirms. Her next commit runs `pre-commit`; a
  failure stops the commit and shows the hook's output.
- Jonas never wants the notice. He turns off the first setting. Hooks stay off everywhere.
- Mara deletes `hooks.json`. Every repository is back to hooks off, and the notice shows once again.

## Pushback

1. **This reverses a settled decision.** `ops-security-posture` says: "The app never runs repo
   hooks. Not behind a flag, not after a trust dialog." It also lists a per-repo trusted flag under
   its ideas for later. Building this needs that decision, `SECURITY.md`, Help and `PLAN.md` changed
   on purpose. The first three parts (wording, said once, the notice setting) do not need it and can
   ship alone. Recommendation: build them as step one and decide on running hooks separately.
2. **"Said once" means it is easy to forget.** Months later a missing hook is silent. Idea: a small
   permanent "hooks skipped" mark near the commit field in such a repository, with the names in its
   tooltip. It costs one line and replaces nagging.
3. **Hooks change after the opt-in.** A pull, a branch switch or an agent can add or rewrite a hook.
   Recommendation: store a hash of each hook file with the opt-in; any change turns hooks off for
   that repository and says which file changed. Without this, "yes" once means "yes to any future
   code".
4. **A hash does not cover what a hook calls.** `pre-commit` may run a script in the working tree,
   so reviewing a stranger's branch with hooks on runs the branch's code. The confirm text must say
   so.
5. **Husky-style repositories would still be refused.** A repository that sets `core.hooksPath` in
   its own config is refused every write today (`refusedEntries` in `git_preflight.dart`). Turning
   hooks on must either allow that one key for the opted-in repository (and treat the folder, often
   tracked, as in point 4) or say plainly that such repositories are not supported.
6. **The opt-in is not only hooks of this repository.** Today the user's global `core.hooksPath` is
   switched off too. Opting in means "run what git would run in a terminal", global hooks included.
7. **Some hooks never run, opted in or not.** Ops does not push, so `pre-push` in the notice is
   misleading. A merge is made with `merge-tree`, `commit-tree` and `update-ref`, so `pre-merge-commit`
   and `post-merge` do not fire the way they do in a terminal. The notice and the settings should
   name only hooks that an Ops action would have run, and say which actions do not run them.
8. **Relay mode already runs hooks.** The relay's `commit` and `checkout` call plain git; only fetch
   switches hooks off. So today the same click is safe in local mode and runs hooks through Neovim,
   with no notice. Either the settings say "local mode only", or the relay gets the same rule in its
   own change. Recommendation: say it now, decide the relay with this change.

## Design notes

- **Key:** the canonical path of the repository's common git directory
  (`git rev-parse --git-common-dir`), lowercased on Windows. Worktrees share their hooks folder, so
  they share the entry. Never a key from inside the repository (config, `.nvimos`, remote URL).
  A moved or copied repository starts again from off. The open case: a different repository put at a
  path that was opted in; the hook hashes of point 3 cover it.
- **Lifting the guard** (`GitCommand.build`) takes both: no `-c core.hooksPath=<empty folder>` and no
  `--no-verify` on commit, for that repository only. The other flags (`core.fsmonitor`, no textconv,
  the filter and driver refusals) stay.
- **Where hooks stay off anyway:** read commands, fetch and the history auto-fetch (nothing the user
  pressed), and the app's temporary merge worktree (`post-checkout` there would run in a throwaway
  folder).
- **UI:** a hook can be slow, noisy or interactive. Run it without a terminal, show a running state
  with Cancel and a time limit, show stdout and stderr with a failed action (redacted as in S8), and
  keep the commit message on failure. The retry on a locked index must not run a hook twice.
- **Broken file:** kept aside like `state.json` (`state.json.bad-<stamp>`), and everything is off.
- **Tests:** a temp folder for the file (as `Prefs.baseOverride`), the existing marker-hook fixture in
  `test/git_hooks_test.dart`; default off stays proven.

## Open questions

1. "Their options should include two": read here as the two settings above (the notice for new
   repositories; running hooks per project). Is the second option something else, for example a
   choice between "show for every new repository" and "never show"?
2. Should running hooks be built at all, or only steps one (point 1)?
3. Does a hook change turn the opt-in off (recommended), or only warn?
4. Husky-style repositories (point 5): support, or refuse as today?
5. Relay mode (point 8): same rule, or documented as running hooks?
6. Where is the per-project switch: only the open repository in Settings, or also from the notice
   itself? Recommendation: Settings only, with the notice linking there.

## Done means

1. The notice has the new wording and shows once per repository, across restarts; deleting the entry
   brings it back.
2. `hooks.json` holds the state; `state.json` does not.
3. The notice setting works for repositories without a record.
4. If hooks are in scope: off by default, on only after a confirm for that repository, proven by the
   marker fixture, and `SECURITY.md`, Help, Keys and `PLAN.md` say so.
