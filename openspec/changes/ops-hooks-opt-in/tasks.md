# Tasks

## 1. Notice and state

- [ ] 1.1 answer the open questions in the proposal
- [ ] 1.2 `%APPDATA%/nvimos/hooks.json`: load, save, broken file kept aside, a test override
- [ ] 1.3 key by the canonical common git directory
- [ ] 1.4 new wording; shown once per repository, recorded
- [ ] 1.5 Git tab: the notice setting, the list of repositories with Forget

## 2. Running hooks (only if decided)

- [ ] 2.1 per-repository switch with a confirm that names the folder and the hooks
- [ ] 2.2 `GitCommand`: no empty hooks folder and no `--no-verify` for an opted-in repository
- [ ] 2.3 hook hashes; a change turns the opt-in off
- [ ] 2.4 running state, Cancel, time limit, output on failure
- [ ] 2.5 update `ops-security-posture`, `SECURITY.md`, Help

## 3. Checks

- [ ] 3.1 default off: the marker fixture writes nothing
- [ ] 3.2 once per repository across a restart; Forget brings the notice back
- [ ] 3.3 manual: a real repository with a `pre-commit`, opted in and out
