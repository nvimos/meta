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

`%APPDATA%/nvimos/hooks.json`, apart from `state.json`, one entry per project: its directory and the
names and URLs of its remotes.

```json
{
  "version": 1,
  "noticeForNewRepos": true,
  "repos": {
    "c:/users/mara/ws/acme": {
      "remotes": { "origin": "git.example.org/mara/acme" },
      "noticeShown": "2027-01-12T09:14:00",
      "runHooks": false
    }
  }
}
```

A missing file, an unreadable file or an unknown entry means: hooks off, notice not yet shown.
Nothing in this file can ever be read from inside a repository.

### Settings

On the Git tab (the two switches are the recommended reading, open question 1):

- **Tell me when a new repository's hooks are skipped** (on by default). Off: no notice for
  repositories without a record; the record is still made.
- **Run git hooks in this repository** (off by default), for the open repository, with the hooks
  folder and the hook names under it.
- A list of the repositories with a record, each with its two states and **Forget** (which removes
  the entry, so the notice comes back and hooks are off).

### No trust prompt

Decided: Ops never asks "do you trust this repository?", not on opening a new one and not later.
Every project starts untrusted and its hooks do not run. The only way to run them is the user going
to Settings and turning them on for that project.

### A project that moved

Decided: a project is tracked by its directory and also by its remotes, on any host (nothing relies
on GitHub). When a project without a record has the remote of a record whose directory is elsewhere,
Ops says "we had this project somewhere else" and keeps its settings. How far that goes for the
hooks switch is pushback 9 and open question 4.

## Use cases

- Mara opens `acme`, which has a `pre-commit`, and commits. She sees "Git hooks skipped for security
  reasons (pre-commit)". Tomorrow she commits again and sees nothing.
- `acme` is her own project and she wants its linter. In Settings, Git, she turns on **Run git hooks
  in this repository**, next to the folder and hook names it lists. Her next commit runs
  `pre-commit`; a
  failure stops the commit and shows the hook's output.
- Jonas never wants the notice. He turns off the first setting. Hooks stay off everywhere.
- Mara moves `acme` to another drive and opens it. Ops recognizes it by its remote: the notice is not
  repeated. As recommended (open question 4), Settings says "enabled earlier at <old path>" beside the
  switch.
- Mara deletes `hooks.json`. Every repository is back to hooks off, and the notice shows once again.

## Pushback

1. **This changes a settled decision.** `ops-security-posture` says: "The app never runs repo
   hooks. Not behind a flag, not after a trust dialog." The user decided to build the per-project
   switch, with the choice made in Settings and never by a prompt. `SECURITY.md`, Help, `PLAN.md` and
   that proposal must be changed to say so. The notice changes can still ship first.
2. **"Said once" means it is easy to forget.** Months later a missing hook is silent. Idea: a small
   permanent "hooks skipped" mark near the commit field in such a repository, with the names in its
   tooltip. It costs one line and replaces nagging.
3. **Hooks change after the opt-in.** A pull, a branch switch or an agent can add or rewrite a hook.
   Recommendation (open question 2): store a hash of each hook file with the opt-in; any change turns hooks off for
   that repository and says which file changed. Without this, "yes" once means "yes to any future
   code".
4. **A hash does not cover what a hook calls.** `pre-commit` may run a script in the working tree,
   so reviewing a stranger's branch with hooks on runs the branch's code. The confirm text must say
   so.
5. **Husky-style repositories would still be refused.** A repository that sets `core.hooksPath` in
   its own config is refused every write today (`refusedEntries` in `git_preflight.dart`). Turning
   hooks on must either allow that one key for the opted-in project or say that such repositories
   are not supported. Recommendation (open question 3): not supported in a first version.
6. **The opt-in is not only hooks of this repository.** Today the user's global `core.hooksPath` is
   switched off too. Opting in means "run what git would run in a terminal", global hooks included.
7. **Some hooks never run, opted in or not.** Ops does not push, so `pre-push` in the notice is
   misleading. A merge is made with `merge-tree`, `commit-tree` and `update-ref`, so `pre-merge-commit`
   and `post-merge` do not fire the way they do in a terminal. The notice and the settings should
   name only hooks that an Ops action would have run, and say which actions do not run them.
8. **Relay mode already runs hooks.** The relay's `commit` and `checkout` call plain git; only fetch
   switches hooks off. So today the same click is safe in local mode and runs hooks through Neovim,
   with no notice. Recommendation (open question 5): the settings and Help say "local mode only" and
   the relay stays as it is.

9. **A remote URL is not proof of identity.** Anyone can write it into `.git/config`: an unpacked
   archive with a copied `origin` and its own `pre-commit` looks like the moved project. Carrying the
   hooks opt-in by URL alone would run untrusted code. Recommendation (open question 4):
   - the notice-shown marker carries over silently
   - the hooks opt-in is only offered in Settings ("enabled earlier at <old path>") and stays off
     until the user turns it on

## Matching by remote

- **Directory first.** A record for the directory wins; remotes are looked at only without one.
- **Normalisation:** `git@host:team/acme.git`, `ssh://git@host/team/acme` and
  `https://host/team/acme.git` are one remote: stored as host and path, no scheme, user, trailing
  slash or `.git`; the host lowercased, the path as written. A non-default port stays. A local path
  remote is stored canonical. Hosts that use different paths for ssh and https will not match, which
  errs on the safe side.
- **Credentials:** anything before `@`, and query strings, are dropped before the URL is stored,
  shown or logged. A token in `https://user:token@host/...` never reaches `hooks.json`.
- **Two clones at once:** while the old directory still exists, the second clone is a new project, not
  a move: its hooks are off and nothing is offered as "moved".
- **Forks:** a fork has another URL and starts new. A shared `upstream` is not a match: compare
  `origin`, or the only remote when it has another name.
- **Several remotes:** all are stored with their names; only the one above is matched.
- **No remote:** tracked by directory only; a moved one starts over.
- **Several old records match:** offer nothing; start as new.
- **Remotes changed in place:** the directory still matches; the stored remotes are updated.

## Design notes

- **Directory key:** the canonical path of the repository's common git directory
  (`git rev-parse --git-common-dir`), lowercased on Windows. Worktrees share their hooks folder, so
  they share the entry. Nothing inside the repository (config, `.nvimos`, remote URL) can turn hooks on; remotes only
  recognize a moved project. The open case: a different repository put at a path that was opted in;
  the hook hashes of point 3 cover it.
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

Decided by the user: running hooks is built; the switch is in Settings only, with no trust prompt;
untrusted by default; path plus remotes are recorded and a moved project keeps its settings.

The five below are **not decided**. Each has a recommendation only.

1. "Their options should include two": which two? Recommendation: two switches, the notice for new
   repositories and running hooks per project, because those are the two choices described.
2. A hook changes or is added after the opt-in: turn hooks off, or only warn? Recommendation: turn
   them off and name the file, so one "yes" is not a "yes" to any future code.
3. A repository with its own `core.hooksPath` (Husky): support, or refuse as today? Recommendation:
   refuse in a first version, because that folder is usually tracked (a checkout changes what runs)
   and support means lifting a refusal aimed at the repository's own config.
4. A moved project: is the hooks opt-in only offered again, or carried over by itself (for example
   when the old directory is gone and the hook hashes match)? Recommendation: only offered, with the
   notice-shown mark carried over, because a URL is not proof of identity (point 9).
5. Relay mode: the same rule, or documented as running hooks? Recommendation: document it, no relay
   change, because git runs inside the user's own Neovim there and a relay rule is its own change.

## Done means

1. The notice has the new wording and shows once per repository, across restarts; deleting the entry
   brings it back.
2. `hooks.json` holds the state; `state.json` does not.
3. The notice setting works for repositories without a record.
4. Hooks are off by default, on only through Settings for that project, with no trust prompt
   anywhere, proven by the marker fixture, and `SECURITY.md`, Help, Keys and `PLAN.md` say so.
5. A moved project is recognized by its remote; no credential is ever in `hooks.json`.
