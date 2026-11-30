# Tasks

## 1. Build

- [ ] 1.1 read `Task:` and `Proposal:` trailers from a commit message, and a `#` token whose text is exactly a task id or a proposal id in this repository; a bare `#230` is not a task
- [ ] 1.2 a hand link still wins over a commit mark; a branch with no marks still matches by the existing name rule
- [x] 1.3 `CLAUDE.md` tells an agent, in any project, to add the hash line and the trailers when a commit belongs to a task or a proposal, and not to use a bare issue number for that

## 2. Acceptance

No hands-on checks. The user asked not to try these in the app.

- [ ] 2.1 a commit with only `#TASK-17` matches that task; a commit with only the `Task:` trailer matches too
- [ ] 2.2 `#17` does not match `TASK-17`
- [ ] 2.3 a mark whose id is not loaded in this repository matches nothing
- [ ] 2.4 a hand-linked branch is the task's branch even when another branch's commits name the same task
