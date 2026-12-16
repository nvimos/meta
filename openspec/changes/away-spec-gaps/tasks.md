# away-spec-gaps tasks

Status: approved (Project Director, 2026-12-16), milestone release26. Each item is a Backlog.md task (project:away).
Do not tick a box until the code is tested and committed.

- [x] 1. Stop loops: unchanged remaining count stalls the job (D61). TASK-376
  Done when: 3 completed runs without a lower count mark the job `stalled`;
  differing output does not prevent it; `resume` resets the counter.

- [ ] 2. Detect a forming loop from very similar output. Moved to
  `away-resume-kinds` (TASK-384): the 3g analysis showed free-text reports are
  0-58% similar (median 36%) with the same content, so text similarity cannot work; the
  report block is compared field by field instead.
  Done when: TASK-384 is done.

- [ ] 3. Hold stay-awake during runs (spec sec 7.4, D6). TASK-377
  Done when: a run sets ES_CONTINUOUS|ES_SYSTEM_REQUIRED and clears it on
  exit; a test uses a seam, and `go test ./...` passes.

- [ ] 4. Capture PATH and resolved make at add (spec sec 5, D7). TASK-378
  Done when: `away add` stores PATH and the make path in `EnvRef`; the tick
  run uses them; `MAKEFLAGS`, `MFLAGS` and `MAKELEVEL` are stripped.

- [ ] 5. Take ui.lock for UI jobs across processes (spec sec 13 Q9). TASK-379
  Done when: a manual `away run` of a UI job and a tick UI job cannot overlap
  in any folder; a test runs two processes against one store.

- [ ] 6. Record shown_dir and resolve junction/subst to one folder (away-list-here).
  TASK-380
  Done when: `add` stores `shown_dir`; a junction and a symlink to one folder
  give one job id and one run lock. Short job numbers stay with TASK-322.

- [ ] 7. Warn at add about power and sleep (spec sec 4.3 step 4). TASK-381
  Done when: `away add` prints a warning on stderr when sleep is enabled or
  the power source is battery; the warning does not reject the add.

- [ ] 8. Settle the add-time snapshot tripwire (spec sec 4.4, sec 12 item 4, D3). TASK-382
  Done when: the Project Director has chosen keep (with a `make -n` check) or
  drop; spec sec 4.3-4.4 and sec 12 item 4 match the choice; no DRY=1 text remains.
