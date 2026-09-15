# Display & Menu Guide

This page covers the on-machine OLED display, the physical Plus/Minus button menu, and the Home Assistant switches that control what shows up on it and how it behaves.

## Physical controls

- **Plus** and **Minus** are the machine's two physical buttons (mapped to the original panel's Plus/Minus).
- **Short press** (~30–500ms):
  - In normal operation (menu closed): adjusts the coffee boiler set point up/down by one degree.
  - Inside the menu: pages through entries, or changes the value currently being edited.
- **Long press** (~500ms–20s):
  - From normal operation: opens the menu.
  - Inside the menu: goes one level deeper into a submenu, toggles/edits the highlighted entry, or — if a value is being edited — confirms it and returns to viewing.
- **While Sleep Mode is on**, both buttons simply wake the machine instead of doing their normal function — matching how the original LCC panel behaved.
- The menu closes itself automatically after 8 seconds without a button press, or immediately if a brew starts (the display always goes to the brew timer during a shot).

On each menu page, a small mark on the right tells you what a long press there will do: `>` means it opens a submenu, a double-arrow means it toggles or opens editing for that page's value. Two pages are deliberately left unmarked — "Back", and the shot counter (a long press on the shot counter page resets it; that's intentionally not hinted at, so it isn't triggered by accident).

## Menu structure

**Main menu** (long-press to open, entries can be hidden — see below):

| Entry | What a long press does |
|---|---|
| Pre-Infusion | Opens the Pre-Infusion submenu |
| Steam | Edits the steam boiler set point directly |
| Eco Mode | Toggles Eco Mode |
| Language | Cycles English ↔ Deutsch |
| Shots | Shows the resettable shot count; long press resets it |
| Sleep | Opens the Sleep submenu |
| Back | Always present — the only entry that can't be hidden |

**Pre-Infusion submenu:** Active (toggle) · Mode (cycles Preset/Custom) · Pressure (edit, seconds) · Pause (edit, seconds) · Back.

- *Pressure* is how long the pump runs and builds pressure before pausing; *Pause* is how long it then stays off before the normal brew continues. Setting Pressure to 0 pauses immediately, i.e. the old fixed-time behavior.
- *Mode* "Preset" uses the RP2040 firmware's own fixed pre-infusion times; "Custom" uses the Pressure/Pause values set here.

**Sleep submenu:** Active (toggle) · Auto After (edit, minutes — 0 means off, steps of 5 up to 600) · Back.

## Showing or hiding menu entries

Six Home Assistant switches, each named **"Menu: `<Entry>`"** (Pre-Infusion, Steam Set Point, Eco Mode, Language, Shot Counter, Sleep Mode), control whether that entry appears when paging through the on-device main menu. All are on by default.

- Turning an entry off just removes it from the on-device menu — the equivalent Home Assistant entity (the Eco Mode switch, the Display Language selector, etc.) is unaffected and stays available in Home Assistant either way.
- "Back" can never be hidden — it's the only way to close the menu without waiting for it to time out.
- If the entry currently being viewed gets hidden while the menu is open, the display jumps to "Back" instead of showing an empty page.

## Calibrating the OLED position

How much of the 128×64 OLED panel is actually visible through the case cutout varies a bit per build. To check it:

1. Turn on **"Calibration Frame"** (Home Assistant) — this takes over the entire display and draws a single rectangle instead of the normal UI.
2. Raise **"Calibration Inset"** (0–30) until all four edges of that rectangle become visible through the case opening. The current inset value is also drawn large in the middle as a readable reference while you adjust it.
3. Turn "Calibration Frame" back off once you've found a value with a clean margin on all sides.

This is a measurement/diagnostic aid, not a setting that feeds back into the real UI layout by itself — it just tells you, by eye, how much margin the actual display content should keep from the edges given your case.
