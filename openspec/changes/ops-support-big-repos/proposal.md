# ops: support big repos

Tags: ops, performance
Status: Open proposal, for after the 2026 release. No backlog task yet.
Milestone: Q1 2027
Milestone-Id: m-3

## Why

The 2026 polish (`ops-polish-2026`, TASK-250 to TASK-252) makes Ops responsive in my home folder:
about 1,500 files in the lists and a `git status` of a few seconds. That is a mid-sized case. Real
projects get far bigger, and Ops should not be the tool I put away when I open one.

The target is that Ops works flawlessly on a massive repository: every cursor move, mode switch,
stage, diff and history scroll as snappy as in a small one, and the slow git calls never in the way
of the keys.

## Examples to hold it to

- **Unreal Engine** (`EpicGames/UnrealEngine` on GitHub, open to anyone who links an Epic account):
  a very large tree, many binary assets, a long history and many branches
- **PHP** (`php/php-src`): a large C codebase with a long history going back decades, many release
  branches and tags

Both are the kind of repository where a poor implementation shows at once: a list that rebuilds per
move, a diff read whole, a log loaded at once, a watcher that sees every build file.

## The idea

- the snappy checks (`make snappy`, `make snappy-app`) get fixtures in the shape of these
  repositories, made the way the 2026 file-list fixture is (randomized names, real shape): a huge
  tree, a long history, many branches and tags
- every mode is held to the frame budget on them: Changes, Add and Ignore, Pull request, History,
  Log, Tasks, Repos
- what can't be made fast is made incremental or lazy: the history read in pages, the file tree
  built as it is opened, big diffs shown in parts, git calls cancelled when the view moves on

## Open questions

- whether the checks run against clones of the real repositories (a big download, licences: Unreal's
  is not open) or only against fixtures in their shape
- which git features help: `core.fsmonitor`, `core.untrackedCache`, the commit-graph, sparse checkout,
  partial clone; which of them Ops should switch on, suggest, or leave alone
- where the limits are for the Neovim backend: the relay's calls and its watcher on a tree this size
