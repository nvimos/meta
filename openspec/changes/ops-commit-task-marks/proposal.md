# a commit says which task and proposal it belongs to

Tags: tasks, git
Status: Done, for TASK-238. Built 2026-11-28 (ops `2c9fa28` and `aa4153e`); every criterion is a
test and they pass (2026-11-30, `test/commit_marks_test.dart`). No hands-on check, by the user's
choice.

## Why

I open a pull request in Ops and I cannot tell which task or proposal produced it. The branch may be called `PR-ops-quoted-diff-paths`, or it may be called `fix-login-timeout` because that is the name the author picked. The commits say what changed. They do not say which piece of planning the change is for.

I already have a hand link: on a task I can pick a branch, and a branch whose name contains `task-17` or the proposal's id is guessed. That guess works for the branches I named that way. It does not work for a branch someone else named, and it does not work in a project I did not set up. The link has to travel with the commits, because the commits are the only thing that is in every git repository, on GitHub and off it, whether or not the project uses Backlog.md.

GitHub's own link is a hash and a number in the commit or the pull request text: `#142` points at an issue in that repository, and `Fixes #142` closes it. That is the whole mechanism. There is no side channel. A custom id such as `TASK-230` is not an issue number, so `#230` would be the wrong thing if issue 230 exists, and nothing if it does not. `#TASK-230` is not a form GitHub turns into a link by itself. GitHub can be taught an autolink for the prefix `TASK-`, once per repository, and only for a prefix followed by a number. A proposal slug such as `ops-quoted-diff-paths` cannot be that kind of link, because it is not a number.

So GitHub cannot be the thing that opens my task. The text in the commit can still be the signal, which is what GitHub taught: whoever commits writes the mark, and whoever reads the commit can see it. Ops reads that text. GitHub shows it. A project that wants GitHub to underline `TASK-230` adds the autolink; Ops does not require that, because most projects will not have it, and a proposal id can never be one.

## The idea

Whoever commits work that belongs to a task or a proposal writes two marks, both, in the same commit message. One is for a person and for a quick scan. One is for git, which already knows how to read a trailer.

The scan line sits in the body:

`#TASK-230` `#ops-quoted-diff-paths`

The trailers sit at the end of the message, in the block git already uses for `Co-Authored-By` and `Signed-off-by`:

```
Task: TASK-230
Proposal: ops-quoted-diff-paths
```

A commit that is only a task has the task mark. A commit that is only a proposal has the proposal mark. A commit that is both has both. A commit that belongs to neither has neither, and nothing is invented for it.

Ops recognizes both shapes, in any repository it opens. A trailer `Task` or `Proposal` (the key, then a colon) is the one it trusts when both are present. A hash mention is accepted so a message written the GitHub way still connects: `#` followed by a task id or a proposal id that exists in this repository. A bare `#230` is not a task. In a project that also uses GitHub, that number is an issue, and Ops leaves it alone.

The id is whatever that project already calls the item. In this project that is `TASK-230` and `ops-quoted-diff-paths`. In another project it is that project's task id and that project's proposal id, if it has them. Ops matches the text against the tasks and proposals it has loaded for the repository it has open. If the repository has no tasks and no proposals, the marks are still valid git text. There is just nowhere to jump, which is the next proposal's problem to say out loud.

A hand link still wins when I set one, because I may know better than a missing mark. The old name rule stays as a fallback for branches that predate the marks. The commit mark is the one that works when the branch is named `fix-login-timeout` and the task number is not in the name.

The same lines go in the pull request description, so the GitHub page shows what the commits say. The commits are the source. A mark that exists only in the description is a hint when a pull request has been fetched. A local review with no GitHub pull request still works, because the commits are enough.

This rule is written into `CLAUDE.md` so an agent committing in any project adds the marks, not only in repositories I created. The rule names the two lines and says not to use a bare `#230`.

In short: the link is text in the commit, written by whoever commits. A hash line for a person, a trailer for git. Ops reads both, in any repository, and only jumps when the id is a task or a proposal that repository actually has. GitHub shows the text. It does not open the task.

## Use cases

I am in Ops, on a project called `webshop`. It has a task `TASK-17`, "migrate invoices to the new schema", and a proposal `invoice-schema`. Someone, or an agent, has a branch `fix-login-timeout` with two commits. I did not name the branch, and I did not create the project's conventions.

### The commits name the task and the proposal

The author ended each commit with `#TASK-17` `#invoice-schema`, and with the trailers `Task: TASK-17` and `Proposal: invoice-schema`. I open the branch as a pull request in Ops. The review can tell that these commits belong to that task and that proposal, because the text is in the commits. This is the whole mechanism. Nothing was configured on GitHub, and the branch name did not have to contain `task-17`.

### The author wrote only the hash line

The message has `#TASK-17` and no trailer. Ops still connects the commit to the task, because the hash form is accepted. The trailer is what I ask agents to write as well, so a later `git interpret-trailers` sees a structured line. A message that has only the trailer also connects. Either shape is enough. Both is what a new commit should have.

### The message says `#17`

Issue 17 on GitHub is a billing question, unrelated to the invoice migration. Ops does not treat `#17` as `TASK-17`. The task is not linked. The author has to write `#TASK-17` or `Task: TASK-17`. A bare number stays a GitHub issue mention.

### The repository has no tasks

I open a small repository that has commits with `Task: NOTE-3` and no Backlog file, no OpenSpec folder, and no task whose id is `NOTE-3`. The mark is still in the commit. Ops has nothing to open. The review does not invent a task to satisfy the mark.

### A hand link disagrees with the commits

I linked `TASK-17` to `wip/invoices` by hand, because that is the branch I am actually reviewing. The commits on `fix-login-timeout` also name `TASK-17`. The hand link is the one the task uses, until I unlink it. The commit marks still say what they say. I am not overruled by a commit I have already contradicted on purpose.

### An older branch has no marks

`task-17-invoices` was committed before this rule. Its name contains `task-17`. The existing name rule still finds it. I am not required to rewrite old history for the link to work. New commits, and the open pull requests I am marking now, carry the text.

## How a commit carries the link

The two forms are the whole format. No new file, no column in a database, no GitHub app.

A commit that belongs to task `TASK-17` and proposal `invoice-schema` ends like this. The hash line is body text. A blank line follows. The trailers are the last block, and `Co-Authored-By` stays last when a commit has one:

```
#TASK-17 #invoice-schema

Task: TASK-17
Proposal: invoice-schema
```

`git interpret-trailers` reads `Task` and `Proposal` because they are `Key: value` lines at the end of the message. The hash line is not a trailer, so it stays above that block. Putting it between trailers would split the block.

Ops, when it looks at a commit message, takes trailer values first. It also accepts a `#` token whose text is exactly a task id or a proposal id loaded for this repository, compared without case. `#TASK-17` matches `TASK-17`. `#invoice-schema` matches that proposal's id. `#17` matches neither, unless some task's id is literally `17`.

The same two lines are what `CLAUDE.md` will tell an agent to add when the work belongs to a task or a proposal. The rule is not limited to nvimos-ops. A project that uses other id shapes still uses these keys. The value is that project's id.

GitHub will show the lines in the commit and in the pull request description. It will not turn `#TASK-17` into a link. A repository admin can add an autolink for the prefix `TASK-` if they want `TASK-17` underlined. Ops does not depend on that setting, and a proposal slug cannot be an autolink, because GitHub's alphanumeric autolinks are a prefix plus a number. The proposal id stays in the trailer and in the hash line for Ops and for a person.

A pull request description should repeat the lines, so the GitHub page and the commits agree. If they disagree, the commits win for a local review. The description is used when Ops has fetched the pull request and the commits on the branch do not carry a mark.

## Impact

The convention is text in commit messages, pull request descriptions, and `CLAUDE.md`. Ops learns to read it where a review already loads commit messages (`lib/state/pr.dart` and the task workspace's branch matching in `lib/tasks/workspace.dart`). No new store. The hand link and the name rule stay.

The open pull requests on `PR-` branches are the first commits written this way. Branches already merged to `main` are not rewritten.

## Open questions

None on the two forms. Trailers are the unambiguous parse, hash lines are the form a person already looks for, and a bare issue number is deliberately not a task. Whether a repository also adds a GitHub autolink for `TASK-` is that repository's choice. Ops works without it.
