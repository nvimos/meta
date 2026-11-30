# Tasks

## 1. Prerelease first

- [x] 1.1 `release.yml` publishes with `--prerelease`
- [x] 1.2 `make release` publishes with `--prerelease`
- [x] 1.3 the weekly gate's handling of unpromoted prereleases decided and done
  (`gh release list` already includes prereleases; comment in `release.yml` records the choice)

## 2. Promote

- [x] 2.1 `promote.yml`: `workflow_dispatch` with a tag, runs
  `gh release edit <tag> --prerelease=false --latest` (tag still required; default newest left)
- [x] 2.2 `make promote tag=` does the same locally (`tool/promote.ps1`)
- [x] 2.3 promote refuses a tag that is not a prerelease

## 3. Verify

- [ ] 3.1 a dispatched release run ends as a prerelease; promote makes it Latest
- [x] 3.2 `PLAN.md` describes the flow
