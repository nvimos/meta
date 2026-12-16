# harness-state-machine tasks

Status: open proposal, discussion only. Each item is a Backlog.md task
(milestone harness). Spec work first; nothing to build yet.

- [ ] 1. Specify states, fields, the `skipped` reasons and the `blocked` flag. TASK-388
  Done when: the proposal lists every state and field, agreed by the Project
  Director.

- [ ] 2. Specify configurable transitions and their checks. TASK-389
  Done when: the spec can express build-review-test-review and several review
  rounds; checks (real diff, green tests) are per-transition settings.

- [ ] 3. Specify actors and limits. TASK-390
  Done when: every state and gate takes its actor from configuration (human,
  agent, automatic); a verifying agent may update OpenSpec and Backlog.md; effort,
  cost and time limits are specified.

- [ ] 4. Specify the graceful wrap-up signal near a limit. TASK-394
  Done when: the spec says when the signal is sent (e.g. 3% left), how the agent
  receives it (a file it checks; socket, pipe or hooks later) and what "save
  progress" means; a limit reached sets the `blocked` flag.
