---
id: TASK-344
title: 'preview pictures: onHost cases for local pictures'
status: To Do
assignee: []
created_date: '2026-12-15'
labels:
  - project:ops
  - 2027-q1
dependencies: []
ordinal: 344000
priority: low
---

## Description

Optional follow-up to TASK-245. `test/preview_pictures_test.dart` keeps the local "pictures of this
machine" cases behind `_offWindows`, together with the Windows-only share and drive cases, so Linux
and macOS run no preview-picture coverage for local pictures.

Add POSIX `onHost` cases for local pictures; the share and drive cases stay Windows-only.

## Verify

- [ ] The CI run on Linux and macOS runs the local-pictures cases of
      `test/preview_pictures_test.dart` and they pass.
