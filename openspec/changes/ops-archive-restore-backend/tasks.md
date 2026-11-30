# Tasks

## 1. Build

- [ ] 1.1 the fallback asks the backend whether the archive destination exists, and reads and writes the original spec bytes through the backend, including a delete when the spec did not exist
- [ ] 1.2 the local backend and the relay resolve that path the same way they resolve `setLines` and `move`; a loaded unmodified buffer is reloaded or wiped
- [ ] 1.3 the `openspec archive` branch is unchanged

## 2. Acceptance

No hands-on checks. The user asked not to try these in the app.

- [ ] 2.1 a failed second spec write still leaves the original bytes, including a CRLF spec, and the call went through the backend's byte read and write
- [ ] 2.2 a spec the attempt created is deleted through the backend
- [ ] 2.3 a destination that already exists is reported by the backend before any spec write
- [ ] 2.4 a planning folder named by `.nvimos`, outside the repo root, is the one restored; a decoy spec at the repo root is untouched
