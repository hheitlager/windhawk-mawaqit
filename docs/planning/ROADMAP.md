# Mawaqit Prayer Clock — Roadmap

## v0.8.0 — Appearance & usability

**Status:** Accepted in Windhawk.

### Completed for v0.8.0

- Windows light/dark appearance updates, theme counterparts, and the Monochrome theme.
- Six taskbar positions, primary/secondary monitor controls, and crowded-taskbar handling for Dynamic center.
- Pill and popup layout, typography, materials, opacity, borders, and custom color roles.
- Configurable hover-open delay, hover-close behavior, click pinning, and popup auto-close handling.
- 12/24-hour prayer-time display with optional AM/PM; countdowns remain duration-based.
- Expanded theme choices and `#RRGGBB` / `RRGGBB` custom-color entry.
- Revised settings hierarchy and user documentation.

### Upgrade behavior

The v0.8.0 settings structure preserves the mosque identifier, selected theme, and taskbar position. Other v0.7.1 settings are not automatically migrated and reset to v0.8.0 defaults. The optional PowerShell migration helper discussed during development is **not included** in the release, so users need to reapply other preferences manually.

## v0.9.0 — Settings, localization & prayer alerts

**Status:** Release candidate.

- Dedicated Settings window with live previews, local saving, and diagnostics.
- Browse yesterday, today, and tomorrow in the prayer schedule, with Gregorian and Hijri dates and a local prayer tracker.
- Optional Windows prayer notifications with per-prayer mute controls and an Advanced test button.
- Downloadable Arabic, Dutch, French, German, and Turkish translations, with English built in.
- More pill and schedule icons, independent next-prayer time visibility, and new popup animations and footer countdown formats.

## Backlog

- Explore Ramadan-specific presentation and other Islamic calendar additions.
- Evaluate full right-to-left layout and additional community translations.
- Consider a stable v1.0.0 after compatibility and stability testing.

---

*Roadmap items may change based on development, testing, and community feedback.*
