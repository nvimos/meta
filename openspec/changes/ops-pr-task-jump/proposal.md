# from a pull request to its task, and back

Tags: tasks, pr, ui
Status: Done, for TASK-235. Built 2026-11-28 (ops `2c87570`); every criterion is a widget test
and they pass (2026-11-30, `test/pr_task_jump_test.dart`). No hands-on check, by the user's choice.

## Why

I browse a pull request to understand what is going on, and the review does not tell me which task or proposal it came from. I browse a task to remember what I asked for, and I cannot jump to the review of the branch that did the work unless I already linked that branch by hand, or the branch name happens to contain the task number.

The link itself has to be in the commits. That is the previous proposal, `ops-commit-task-marks`: a hash line and a `Task:` / `Proposal:` trailer, written by whoever commits, read in any repository. This proposal is only the buttons. It does not invent a second way to encode the link. If the commits do not name a task, there is no button to a task. A hand link and the old name rule still find a branch, as they do today, so older work is not stranded.

What I want is the same move in both directions. From the review, I open the task or the proposal the commits name. From the task or the proposal, I open the review of the branch whose commits name it. That is how I keep context, and how I notice that a branch I am reading is the invoice migration and not a stray fix.

## The idea

Pull request mode grows a header when the commits on the head, the ones that are not in the base, carry a task id or a proposal id that this repository has loaded. The header names each distinct id, the most recent commit's ids first. A task id is a button to that task in Tasks. A proposal id is a button to that proposal in Tasks. An id this repository does not have is shown as text, not as a button that goes nowhere.

Each commit row in the review that carries marks shows those same ids, smaller, so I can see that the second commit belongs to a different task than the first. The header is the branch as a whole. The row is that commit. They can disagree, and the disagreement stays visible. I am not shown a single winner when the commits name two tasks.

Tasks mode grows a Pull request button on a task, and the same button on a proposal. It appears when some local branch, other than the default branch, has commits that name that id, or when the hand link or the name rule already found a branch. One matching branch opens the review, the same review the existing Review button opens, against the default branch. Two matching branches open a menu of those branches. I pick. The button does not guess.

If I opened the review from a task, the banner I already get stays. If the commits name a different task, the header shows both: the task I came from, and the ids the commits actually carry. A disagreement is not hidden.

A proposal that has a task, and whose own id is not in any commit, follows the task. The button uses the task's branch. A proposal whose commits name it directly uses those commits, even if the task's branch is different. If those two branches differ, the menu lists both, and the one the commits name for the proposal is first.

This does not create a pull request on GitHub. It opens the local review Ops already has. A repository with no tasks and no proposals shows the ids as text in the header, when the commits have them, and has no Tasks row to open.

In short: the commits say the id, and the buttons follow the id. From the review I open the task or the proposal. From the task or the proposal I open the review. Several ids stay several ids. No mark means no new button, and the old link by hand still works.

## Use cases

I am in Ops on `webshop`. Task `TASK-17` is "migrate invoices to the new schema". The proposal is `invoice-schema`. The branch `fix-login-timeout` has two commits. Both end with `#TASK-17` `#invoice-schema` and the trailers `Task: TASK-17` and `Proposal: invoice-schema`. I did not link the branch by hand. The branch name does not contain `task-17`.

### I am reading the pull request

I set the head to `fix-login-timeout`. A header appears above the files: `TASK-17` and `invoice-schema`. I click `TASK-17`. Tasks opens on that task, with its description and its checklist. I click `invoice-schema`. Tasks opens on that proposal. I did not search the task list, and I did not need the branch to be named after the task.

### One commit belongs to a different task

The second commit also carries `Task: TASK-18`, a follow-up to print the new invoice totals. The header lists `TASK-17`, `invoice-schema`, and `TASK-18`, with `TASK-17` first because the latest commit names it. The second commit's row shows `TASK-18`. I can see the branch is not one task. Nothing is collapsed into the latest id.

### I am on the task and I want the review

I open `TASK-17`. A Pull request button sits with the existing branch row. I click it. Pull request mode opens with `fix-login-timeout` as the head and `main` as the base, which is the review I would have opened from Review if the branch had already been linked. The commits are why the button is there.

### Two branches name the same task

`fix-login-timeout` and `wip/invoices` both have commits that name `TASK-17`. The button opens a menu with those two names. I pick `wip/invoices`. I am not dropped onto whichever branch happened to sort first.

### I linked a branch by hand, and the commits are silent

`TASK-17` is linked to `wip/invoices`, and that branch's commits have no marks. The existing Review button is still there, from the hand link. The new button uses that same branch, so I am not punished for work that predates the marks. If I unlink it, and nothing else matches, the button goes away.

### The commits name an id this repository does not have

A commit says `Task: NOTE-3`. `webshop` has no such task. The header shows `NOTE-3` as plain text. It is not a button. I can read it. I cannot jump.

### I came from the task, and the commits disagree

I clicked Review on `TASK-17`, which is linked to `wip/invoices`. Those commits name `TASK-18`. The banner still says I came from `TASK-17`. The header also shows `TASK-18`, as a button. I can see that the branch I opened and the commits do not tell the same story.

## How the buttons use the marks

The marks are the ones `ops-commit-task-marks` defines. This change does not parse a second syntax.

Pull request mode already loads the commits between the base and the head. For each of those commits, read the trailer and the hash line. Collect the distinct task ids and proposal ids. Look each one up with the workspace's existing task and proposal lookup, the same lookup the task list uses. An id that resolves becomes a button. An id that does not resolve becomes text.

The header is a row in the pull request view, above the file list, not a dialog and not a tooltip. The pointer is the hand on a button, and the tooltip says "Open this task" or "Open this proposal". A text id has no pointer and no tooltip that pretends it opens. Clicking a button switches to Tasks and selects that item, the same move the review banner's task id already makes when I came from Tasks.

On a commit row, the ids that commit carries are the same chips, smaller, and they make the same jump.

In Tasks, the task detail already has a branch row: a linked branch, Review, and Link a branch. The Pull request button is added there. The proposal detail gets the same button. The branch it opens is chosen in this order: a hand link on the task, if I set one; else a local branch whose commits name this task or this proposal; else the branch the existing name rule would have found. One branch opens the review. More than one opens a menu. The review is the existing one: that branch against the default branch. It does not push, and it does not open GitHub.

The existing Review button stays. The new button is the one that can appear before I have linked anything, because the commits already said so.

## Impact

Pull request mode (`lib/ui/pr_view.dart`, `lib/state/pr.dart`) and the task and proposal details (`lib/ui/tasks/task_detail.dart`, `lib/ui/tasks/change_detail.dart`). The lookup of marks is the one from `ops-commit-task-marks`. No new store. No GitHub pull request is created.

## Open questions

None on the direction of the jump, or on showing every id when the commits disagree. A menu when two branches match is the choice, rather than picking the newest branch in silence, because a silent pick is how I open the wrong review and do not notice.
