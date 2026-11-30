# Tasks

## 1. Art

- [x] 1.1 `assets/icon/ops-dev.svg`: the ops icon with a wrench, handle from the bottom-right corner,
  head toward the centre, jaw facing the middle; an outline in the background colour
- [x] 1.2 render the frames (16, 24, 32, 48, 256) and check the wrench reads at 16 px

## 2. Build

- [x] 2.1 `make icon` writes `app_icon_dev.ico` too (`tool/icon.ps1 -Svg ... -Out ...`)
- [x] 2.2 `Runner.rc` picks `app_icon_dev.ico` under `_DEBUG`
- [x] 2.3 one debug and one release build: the wrench only on the debug exe, its window and taskbar
  (2026-11-30: the exe icons were compared, and then a fresh Debug and a fresh Release build from
  `main` were started and the icon each window registers read with `GetClassLongPtr(GCL_HICON)` —
  the same HICON Windows draws in the title bar, the taskbar and Alt+Tab. Debug: the ring with the
  wrench; Release: the plain ring. No screenshot was needed, and neither window set its own icon
  with `WM_GETICON`, so both come from `IDI_APP_ICON` in the exe as `make icon` left it)
