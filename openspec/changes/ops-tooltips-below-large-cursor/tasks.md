# Tasks

- [ ] 1 on a real machine: which value follows the accessibility pointer size (`CursorBaseSize`,
  `CursorSize`, `SM_CYCURSOR`), at sizes 1, 6 and 15 — inferred from docs + this machine (size 4 →
  `CursorBaseSize` 80, `CursorSize` 4, `SM_CYCURSOR` stuck at 32); map N → 16*(N+1) px. Live try-out
  is Phase 1.
- [x] 2 read it in the runner, hand it to Dart; read it again on `WM_SETTINGCHANGE`
- [x] 3 `TooltipThemeData.verticalOffset` from the pointer size, app-wide
- [x] 4 Settings: Tooltip distance, Automatic or a number; shows what Automatic found
- [x] 5 tests; `PLAN.md` (Settings)
