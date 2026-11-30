# Tasks

## 1. Build

- [ ] 1.1 the fallback in `Workspace.archive` does not write Done, and does not leave a spec
  half-merged, unless the folder move has succeeded
- [ ] 1.2 a failed spec write or a failed move restores anything already written, or never writes
  it; the error still comes back to the caller
- [ ] 1.3 the branch that calls `openspec archive` is unchanged

## 2. Acceptance

No hands-on checks. The user asked not to try these in the app.

- [ ] 2.1 a temp-repo test whose second spec write fails: task status, both spec files, and the
  change folder match the bytes from before the call, and the call returns an error
- [ ] 2.2 a temp-repo test whose folder move fails: the same, nothing marked Done, specs unchanged
- [ ] 2.3 a temp-repo test that succeeds: specs merged, task Done, folder under
  `openspec/changes/archive/`
- [ ] 2.4 when `openspec --version` succeeds, the fallback is not used
