# Mawaqit Prayer Clock

Bring your mosque’s prayer times to the **Windows 11 taskbar** with a live countdown, a prayer schedule popup, and customizable themes. An unofficial [Windhawk](https://windhawk.net/) mod.

> This documentation covers **v0.9.0**. Check the [Windhawk catalog](https://windhawk.net/mods/windhawk-mawaqit) for the version currently available to install.
>
> **Before upgrading from v0.7.1:** back up your current settings. The new settings structure resets existing appearance, layout, popup, display, and custom-color choices to v0.8.0 defaults. Your **mosque identifier, selected theme, and taskbar position** are preserved. The release does not include the optional PowerShell migration helper; reapply other settings manually.

## Screenshots
Choose a style that matches your Windows desktop.

| Windows / System | Catppuccin Mocha |
|:---:|:---:|
| ![Windows](https://raw.githubusercontent.com/hheitlager/windhawk-mawaqit/main/screenshots/Mawaqit-Windows-System-Default-v090.png) | ![Catppuccin](https://raw.githubusercontent.com/hheitlager/windhawk-mawaqit/main/screenshots/Mawaqit-Catppuccin-Mocha-v090.png) |

|                                                          Prayer Tracker                                                          |                                                    Custom Settings Window                                                     |
| :------------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------: |
| ![Catppuccin](https://raw.githubusercontent.com/hheitlager/windhawk-mawaqit/main/screenshots/Mawaqit-Tracker-and-Bells-v090.gif) | ![Emberveil](https://raw.githubusercontent.com/hheitlager/windhawk-mawaqit/main/screenshots/Mawaqit-Custom-Settings-v090.gif) |
## At a glance

- Next prayer, scheduled time, and live countdown on your taskbar
- Dedicated Settings window with live previews, local saving, and diagnostics.
- Browse yesterday, today, and tomorrow in the prayer schedule, with Gregorian and Hijri dates and a local prayer tracker.
- Optional Windows prayer notifications with per-prayer mute controls and an Advanced test button.
- Downloadable Arabic, Dutch, French, German, and Turkish translations, with English built in.
- More pill and schedule icons, independent next-prayer time visibility, and new popup animations and footer countdown formats.
- **26 predefined themes** plus a Custom theme, with independent pill and popup color overrides
- Six taskbar positions and primary/secondary monitor controls
- 12-hour or 24-hour prayer times, optional AM/PM, and optional Hijri date
- Floating or taskbar-attached pill and popup layouts, with configurable typography and materials
- Mawaqit schedule retrieval with local caching

## Getting started

1. Install [Windhawk](https://windhawk.net/) and find **Mawaqit Prayer Clock** in its mod catalog.
2. Enable the mod. In v0.9.0, right-click the taskbar clock and choose **Settings**. If the clock is not visible yet, use Windhawk’s mod **Settings** tab.
3. **Find your mosque.** Visit [Mawaqit](https://mawaqit.net/) if you already know its page, or [search Google for a Mawaqit mosque near you](https://www.google.com/search?q=mawaqit+mosque+near+me). Open the mosque’s Mawaqit page and copy its full URL or mosque ID (the last part of the URL) into the mod’s **Mosque** setting.

![Where to find the mosque ID](screenshots/Mawaqit-Mosque-Identifier.png)

4. Pick a theme and preferred taskbar position. You're ready!

## Make it yours

See the **[Theme Gallery & Customization Guide](docs/guides/THEMES.md)** for the theme list, color roles, and override examples. See the **[Configuration Reference](CONFIGURATION.md)** for every setting and default.

![Desktop integration](screenshots/My-Desktop-v090.png)

The screenshots currently in this repository show v0.7.1. They illustrate the themes and placement, rather than the current Settings window.

## Guides & project information

| Guide | What you'll find |
|---|---|
| [Themes](docs/guides/THEMES.md) | Theme list, color roles, and custom overrides |
| [Configuration](CONFIGURATION.md) | Settings, valid values, and defaults |
| [Troubleshooting](TROUBLESHOOTING.md) | Common issues and diagnostics |
| [Changelog](docs/releases/CHANGELOG.md) | Released and candidate milestones |
| [Release notes](docs/releases/RELEASE_NOTES.md) | Detailed release information and upgrade notes |
| [Development](docs/development/DEVELOPMENT.md) | Source versions, testing, and contributing |
| [Roadmap](docs/planning/ROADMAP.md) | Current milestone and planned work |

## Compatibility

Windows 11 with Windhawk (2.0+ recommended). Internet access to `mawaqit.net` is needed to retrieve schedules; the mod uses a local cache when available. Windows taskbar internals may change across builds, and other taskbar mods may affect positioning.

The mod also contacts GitHub over HTTPS to check the language catalog and download selected packs. Settings overrides and tracker marks are stored locally. No account is required.

This is an independent, unofficial community project, **not affiliated with or endorsed by Mawaqit**. Verify important prayer times with your mosque. Licensed under [MIT](LICENSE).
