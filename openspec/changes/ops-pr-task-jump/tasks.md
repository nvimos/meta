# Tasks

## 1. Build

- [ ] 1.1 the pull request header lists every task id and proposal id carried by the commits that are not in the base, most recent first; a resolved id is a button to that item in Tasks, an unknown id is text
- [ ] 1.2 a commit row shows the ids that commit carries, and they jump the same way
- [ ] 1.3 a task and a proposal gain a Pull request button: one matching branch opens the existing review against the default branch; two or more open a menu
- [ ] 1.4 the button's branch is the hand link if I set one, else a branch whose commits name this id, else the branch the name rule already finds; no match, no button
- [ ] 1.5 a review opened from a task still shows that task when the commits name a different one

## 2. Acceptance

No hands-on checks. The user asked not to try these in the app.

- [ ] 2.1 a head whose commits name `TASK-17` and `invoice-schema` shows both, and each button selects that item
- [ ] 2.2 two commits naming two tasks show both in the header, and the older commit's row shows its own id
- [ ] 2.3 `Task: NOTE-3` with no such task is text, not a button
- [ ] 2.4 two branches naming one task open a menu; one branch opens the review
- [ ] 2.5 a hand-linked branch with no commit marks still has the button, on that branch
