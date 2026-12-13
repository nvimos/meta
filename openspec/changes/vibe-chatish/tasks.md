## 1. Build

- [ ] 1.1 project folder, `go.mod`, `CLAUDE.md` with the reference, state files
- [ ] 1.2 prompt from argument, `-p`, standard input
- [ ] 1.3 run an agent, stream its answer, pass on its exit code
- [ ] 1.4 recognise quota errors and fall through to the next agent
- [ ] 1.5 review by a different model; fix what it finds

## 2. Verify

- [ ] 2.1 tests with fake agents: success, quota then success, all out of quota, other failure stops
- [ ] 2.2 a separate agent uses the built program as a user would
- [ ] 2.3 by hand: one real prompt while `vibe` is out of budget
