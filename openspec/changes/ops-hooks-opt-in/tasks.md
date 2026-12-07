# Tasks

## 1. Notice and state

- [ ] 1.1 the user answers the open questions in the proposal
- [ ] 1.2 `%APPDATA%/nvimos/hooks.json`: load, save, broken file kept aside, a test override
- [ ] 1.3 key by the canonical common git directory; store remote names and normalised URLs, no
  credentials
- [ ] 1.3a recognize a moved project by its remote (old directory gone); notice marker carries over
- [ ] 1.4 new wording; shown once per repository, recorded
- [ ] 1.5 Git tab: the notice setting, the list of repositories with Forget (the two switches depend
  on the recommendation, question 1)

## 2. Running hooks

- [ ] 2.1 per-project switch in Settings only, showing the folder and the hooks; no trust prompt
- [ ] 2.1a a moved project: "enabled earlier at <old path>" beside the switch, off until turned on (depends on the recommendation, question 4)
- [ ] 2.2 `GitCommand`: no empty hooks folder and no `--no-verify` for an opted-in repository
- [ ] 2.3 hook hashes; a changed or added hook turns the opt-in off and names the file (depends on the recommendation,
  question 2)
- [ ] 2.3a a repository with its own `core.hooksPath` stays refused; Settings says it is not supported (depends on the recommendation, question 3)
- [ ] 2.3b Settings and Help: the switch is local mode only, relay mode runs hooks; no relay change (depends on the
  recommendation, question 5)
- [ ] 2.4 running state, Cancel, time limit, output on failure
- [ ] 2.5 update `ops-security-posture`, `SECURITY.md`, Help

## 3. Checks

- [ ] 3.1 default off: the marker fixture writes nothing
- [ ] 3.2 once per repository across a restart; Forget brings the notice back
- [ ] 3.2a matching: ssh and https forms, two clones, a fork, no remote, several remotes, a URL
  with a token
- [ ] 3.3 manual: a real repository with a `pre-commit`, opted in and out
