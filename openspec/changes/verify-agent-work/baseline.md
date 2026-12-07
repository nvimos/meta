# Baseline: the relay, the Neovim config and this repo (2026-12-07)

Same concepts as "Where Ops stands" in [proposal.md](proposal.md). Read from workflows, make
targets, instructions and task files; no tests were run. `n/a`: the concept does not fit a project
that ships no code or no releases (a judgement, change it if wrong).

## Relay

| Concept                    | Status  | Gap                                                  |
|----------------------------|---------|------------------------------------------------------|
| Done means proven          | missing | instructions cover commit messages only              |
| Use it like a user         | partly  | headless RPC tests; no run with the user's editor    |
| Builder does not grade     | missing | no review in a fresh context                         |
| One-way doors              | missing | no list; non-loopback serve does ask for `!`         |
| Corrections become checks  | missing | no recorded corrections or lint step seen            |
| Feature map                | yes     | function and protocol tables in README and plan      |
| Saved verify recipe        | partly  | `make test`; no verify skill                         |
| Performance holds          | missing | no timing check seen                                 |
| Release gate               | partly  | CI on `main` and pull requests; no releases seen     |
| Agent walks each release   | n/a     |                                                      |
| Revert or escape rate      | missing |                                                      |
| Judge for subjective taste | n/a     |                                                      |

- CI runs on Linux only, with stable Neovim; other pushed branches get no run
- The last three runs on `main` passed
- README and plan still use the old checkout folder names

## Neovim config

| Concept                    | Status  | Gap                                                  |
|----------------------------|---------|------------------------------------------------------|
| Done means proven          | partly  | must say what was not run; no proof asked for        |
| Use it like a user         | partly  | testing by hand, on purpose; agents run only if told |
| Builder does not grade     | missing | no review in a fresh context                         |
| One-way doors              | partly  | commit and push need asking; no single list          |
| Corrections become checks  | partly  | many rules are only prose                            |
| Feature map                | yes     | README, cheatsheet, a readme for the main profile    |
| Saved verify recipe        | partly  | `tests/` targets; no verify skill                    |
| Performance holds          | partly  | startup and test timings; no gate seen               |
| Release gate               | missing | no CI workflow in the repo                           |
| Agent walks each release   | missing |                                                      |
| Revert or escape rate      | missing |                                                      |
| Judge for subjective taste | partly  | contrast targets for colors; the rest is by eye      |

- The default test run leaves slow cases out and says so
- The instructions tell agents not to run tests unless asked, which conflicts with "done means
  proven": a question for part one

## This repo

| Concept                    | Status  | Gap                                                  |
|----------------------------|---------|------------------------------------------------------|
| Done means proven          | partly  | `Needs Test` and `## Verify`; the boxes pile up      |
| Use it like a user         | partly  | Ops reads these files; its test for that skips in CI |
| Builder does not grade     | partly  | `Done` waits for the user; no review of the text     |
| One-way doors              | missing | commits and large pushes are automatic; public repo  |
| Corrections become checks  | missing | naming and format rules are only prose               |
| Feature map                | partly  | `openspec/specs` has three capabilities              |
| Saved verify recipe        | missing | `make` lists tasks; nothing checks them              |
| Performance holds          | n/a     |                                                      |
| Release gate               | missing | no workflow; no format or link check                 |
| Agent walks each release   | n/a     |                                                      |
| Revert or escape rate      | missing |                                                      |
| Judge for subjective taste | n/a     |                                                      |

- `CLAUDE.md` here has stale facts about the Ops and relay folders and the Flutter SDK, and its
  "no worktrees or branches unless asked" is worth comparing with how work goes now

## Not checked

- The repositories of the plugins that live beside the config
- GitHub settings: branch protection, required checks
- Test code, so what the tests really assert
- Local agent settings and user-level instructions or skills
- Whether the Neovim config's tests or the relay's tests pass on Windows today
