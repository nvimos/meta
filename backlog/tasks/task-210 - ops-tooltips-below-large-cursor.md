---
id: TASK-210
title: 'ops tooltips: place them below a large mouse pointer'
status: Done
assignee: []
created_date: '2026-11-23'
updated_date: '2026-12-04'
labels:
  - project:ops
  - ui
  - accessibility
dependencies: []
ordinal: 210000
---

## Description

ops: with Windows' large mouse pointer (Accessibility > Mouse pointer size), tooltips appear under the pointer and are hidden by it. Detect the pointer size (`CursorBaseSize`, re-read on `WM_SETTINGCHANGE`) and move every tooltip below it (`TooltipThemeData.verticalOffset`); a Settings row (Tooltip distance: Automatic or a number) for when detection is wrong.

Change: `openspec/changes/ops-tooltips-below-large-cursor/`

## Notes

2026-12-04, the user tried it: tooltips sat too far from the pointer, and Automatic picked a size
that did not match the pointer. New rule from the user, built on branch `PR-tooltip-placement`:
- a tooltip sits just above the pointer's tip, centred on it; the gap is half the pointer's size,
  at most 8 px (the user said "half the cursor size but no more than 8 pixels", read that way)
- near the top edge of the window, where it does not fit, it goes below the whole pointer
- what Automatic got wrong: Windows draws the pointer at `CursorBaseSize` times the display scale,
  so in the app's logical px it is the base size itself; Automatic also divided by the scale (an
  80 px pointer read as 64 at 125 %), and the old placement measured from the control's centre
- the Settings number is now the pointer size; Automatic shows "pointer 80 px"

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 with a large pointer every tooltip shows fully below it
- [x] #2 a pointer size change in Windows applies without a restart
- [x] #3 Settings can set the distance by hand
<!-- AC:END -->

## Verify

Hands-on checks, kept apart from the build steps.

- [x] Accessibility pointer sizes 1, 6 and 15: tooltips sit just above the pointer, at most 8 px away (Automatic)
- [x] a control at the top of the window: the tooltip shows below the pointer, clear of it
- [x] Changing the pointer size in Windows moves the next tooltip without a restart
- [x] Settings → Window → TOOLTIPS: Automatic shows what was found; a fixed number overrides it

## Closed

- 2026-12-19: the user says cursor-size tooltips are fine; closed for now, reopen if it comes back.
