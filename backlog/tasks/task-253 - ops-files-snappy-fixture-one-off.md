---
id: TASK-253
title: 'ops: one-off files_snappy fixture — capture rules, audit, do not refresh'
status: Done
assignee: []
created_date: '2026-12-03'
labels:
  - project:ops
  - performance
  - tests
milestone: release26
milestone_id: m-0
dependencies:
  - TASK-252
ordinal: 253000
---

## Description

Part of the OpenSpec change `ops-polish-2026` (milestone release26). Closes the privacy and process
half of TASK-252's file-list fixture.

`test/fixtures/files_snappy.json` in nvimos-ops is a **one-off** capture (2026-12-03) of a large
real repository's file list so `make snappy` / `make snappy-app` exercise Changes, Add and Ignore
and Pull request at home-folder scale. It is **not** a living mirror of that repository and is
**not** intended to be regenerated as routine maintenance. Day-to-day work leaves the checked-in
JSON alone. Rebuild only if the fixture is lost or must be replaced on purpose.

### What was done (2026-12-03)

- Built `tool/files_fixture.dart` and `make snapshot-files from=…` (TASK-252): reads git status /
  ls-files, applies a private rules file, writes the JSON the snappy unpacker consumes.
- Kept the allow/deny map **outside every repository**: `%APPDATA%/nvimos/files-fixture.rules`
  (never commit it). Verbs: `drop <path>` (path absent from the fixture entirely), `names <path>`
  (path kept for list shape, text replaced with filler). Folder rules end in `/`.
- Tool backstops: text only for non-binary files ≤ 64 KB; any secret-like string (private key, SSH
  public key shapes, common token shapes, password/secret/token assignments, netrc password lines,
  email addresses) strips that file's text and is reported on the run.
- User decisions on categories (no path inventory in this task or in the public repo): personal
  documents and work notes dropped; adult-adjacent plan trees dropped; SSH material dropped or
  names-only; AI agent session logs, git identity and similar names-only; private LAN addresses
  left as text by explicit choice; username residual in some paths/text acknowledged.
- Captured the fixture once into `test/fixtures/files_snappy.json`.
- Audited the checked-in JSON against the rules and the same secret-like / adult-ish checks:
  - no `drop` path present in the fixture
  - no `names` path still carrying real text
  - no secret-like text left in `contents`
  - no adult-ish word hits in `contents`
  - one hardware-key-related playbook still had text with credential keywords → text stripped and
    the path moved to names-only in the private rules (path not listed here)
  - residual: path **names** still reflect real layout (including a names-only key-ish path under a
    multiplexer dir); a small number of content files still mention the machine username; that was
    accepted for this one-off
- Documented one-off policy in nvimos-ops `CLAUDE.md`, the Makefile target blurb, and the header of
  the private rules file. **Do not** publish the list of dropped or names-only paths in tasks,
  commits, or the public tree — those paths are the private part.

### If it must be rebuilt later

1. Edit `%APPDATA%/nvimos/files-fixture.rules` only on the machine that owns the source repo.
2. `cd` nvimos-ops → `make snapshot-files from=<source-repo>`.
3. Audit the JSON (rules honored, secret-like and adult-ish scans clean, spot-check risky path
   shapes). Do not paste dropped paths into chat logs or tickets.
4. User reviews the fixture; only then commit/push the JSON.

### Deliberately not done

- No CI job that regenerates the fixture from a private tree.
- No checked-in copy of the rules file.
- No catalog of excluded paths in nvimos-meta or nvimos-ops.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 `files_snappy.json` treated as a one-off capture, not a refresh cadence
- [x] #2 private rules file outside all repos; public docs never list dropped paths
- [x] #3 audit of the checked-in fixture: rules honored, no secret-like or adult-ish text in contents
- [x] #4 CLAUDE.md / Makefile / rules header say do not routine-regenerate; point at this task
- [x] #5 process for a rare rebuild is written here without a path denylist
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [ ] User opens `test/fixtures/files_snappy.json` (or a path sample) and is willing to push it
- [ ] `make snappy` still green with the fixture after the post-audit text strip
- [ ] Confirm `%APPDATA%/nvimos/files-fixture.rules` is not tracked in any git repo
