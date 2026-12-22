---
id: TASK-302
title: 'ops: the "Could not start" notice shows the raw Dart error and an engine source path'
status: Needs Test
assignee: []
created_date: '2026-12-09'
labels:
  - project:ops
  - polish
milestone: release26
milestone_id: m-0
dependencies: []
ordinal: 302000
priority: low
---

## Description

Found by the first window run of `verify-local-editor-missing` (TASK-160, branch
`PR-ti4-by-sonnet-task-160`). With a saved editor command for a program that does not exist, `o` on a
task shows the notice:

`Could not start Your choice: The system cannot find the file specified (at
../../../flutter/third_party/dart/runtime/bin/process_win.cc:593)`

The words after the colon are Dart's `ProcessException` text, with the engine's source path in it.
A person reads "Could not start" and the program's name, then what Windows said, without a file in
the Flutter engine. "Your choice" also reads oddly; it is whatever label the open action passes.

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 the notice names the command that could not start and Windows' reason, with no source path
- [x] #2 the label before the colon says what was being opened (the editor, the folder), not "Your choice"
  - "Could not start the editor <program>: <reason>"; the folder opener keeps "Could not open the folder"
    and drops the source position. The terminal and trash messages have the same raw text; left alone
- [x] #3 a widget test holds the text, and `verify-local-editor-missing` still verifies
  - the test is done (`test/local_editor_open_test.dart`, Ops branch `PR-ti5-sonnet-task-302`); the
    window case is on `PR-ti4-by-sonnet-task-160`, outside this stack, so it was not run on this change
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] `verify-local-editor-missing` (`make test-interactive case=verify-local-editor-missing`) reads the new text

## Notes

- 2026-12-22: `verify-local-editor-missing` verified in the real window (Ops `da338b1`, `results/verify/main/report-7.md`). The
  notice reads "Could not start the editor no-such-editor.exe: The system cannot find the file specified".
