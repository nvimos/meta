# away-explain-codes: human-readable explanations of OS error codes

Status: Approved, 2026-12-15 (Project Director). Milestone: release26 (m-0).

## Why

Away surfaces raw codes from the OS: task last results, exit codes, Win32
and HRESULT errors. Seen 2026-12-15: the scheduled task failed every run
with `-2147024894` (0x80070002, file not found) for 1.5 h and nothing
explained it. The Project Director should not have to search the web for
a code the application could explain.

## What

- A small table of codes with a one-line plain explanation and, where
  useful, a hint at the likely away cause and fix.
- Only codes proven stable for many years (15-30): documented Win32
  errors, HRESULTs wrapping them (0x8007xxxx), Task Scheduler results
  (0x41xxx), well-known process exit codes (0xC000013A, 0xC0000005).
- Separate lists per OS: Windows first; Linux and macOS (errno, signals,
  128+N exit codes) when away runs there.
- Shown wherever a code is shown: `away info`, `away list -v` (the full
  field listing), `away logs`/run log footers, away.log entries.
- Unknown codes are printed as is, with hex form for HRESULTs.

## Open (the builder interprets)

- Exact placement and format of the explanation per command; suggestion:
  `0x80070002 (file not found: the task's program does not exist)`.
- Whether to also call FormatMessage at run time for codes not in the
  table (system text, localized) or keep the table only.

## Tasks

One task per code (or small family of codes):

- TASK-371: 0x80070002 / -2147024894 / Win32 2, file not found.
