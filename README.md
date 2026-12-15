<h1 align="center">Clip Studio Tabmate - Shortcut Remote Driver for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-8957e5?style=flat" alt="Version v1.0"></p>
​
<p align="center"><i>Clip Studio Tabmate - shortcut remote, pen display controller, brush and zoom mapping, undo hardware buttons</i></p>

<p align="center"><img src="./assets/cover.png" alt="Clip Studio Tabmate on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Windows 10/11 Setup Guide</h2>

<p align="center">
  <a href="https://high-old-link.github.io/clip-studio-tabmate/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a per-application profile switcher so the button map changes automatically when the active window moves between Clip Studio Paint and other drawing tools.
* Fixed a bug where holding the zoom rocker during a canvas rotation left the zoom level stuck until the device was replugged.
* Improved button debounce timing, reducing accidental double-fires on the undo and redo keys during fast brush strokes.
* Added a "Reset to Default Map" entry under Tools > Tabmate Settings that restores the factory brush, zoom, and undo bindings in one step.
* Updated the bundled HID driver package to 2.4.1 for better enumeration on USB 3.x hubs and Thunderbolt docks.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3 | 2026-02-18 | Per-app profiles, zoom rocker fix, debounce tuning |
| 2026.2 | 2026-01-07 | Brush size dial sensitivity slider, undo repeat rate |
| 2025.4.1 | 2025-11-21 | Hotfix for stuck modifier keys after sleep |
| 2025.4 | 2025-10-30 | New default map, tray icon status, driver 2.3.9 |
| 2025.3 | 2025-09-12 | Button remap editor, profile export to JSON |

## Core features

* Maps brush size, zoom, undo, redo, and layer navigation to the Tabmate hardware buttons.
* Ships a default button map tuned for Clip Studio Paint brush and canvas work.
* Stores separate button maps per application profile and switches them on window focus.
* Includes a remap editor with key capture, modifier combos, and repeat-rate control.
* Exports and imports profiles as JSON files for moving settings between machines.
* Runs from the system tray with a connection indicator and a quick profile picker.
* Detects the Tabmate over USB HID and reconnects automatically after sleep or replug.
* Keeps input handling inside the driver so the remote works without extra scripting.

## Migration from previous versions

Version 2026.3 moves profiles out of the registry and into `%APPDATA%\ClipStudioTabmate\profiles\` as JSON files, so existing button maps are no longer read from the old registry keys. The legacy single-map setting is imported once on first launch, and the old "Global Map" entry is replaced by a "Default" profile that applies when no application profile matches.

To upgrade, install 2026.3 over the previous version, then open Tools > Tabmate Settings and confirm the imported Default profile looks correct. Before upgrading, back up your old map by exporting it from 2025.4 if you want to keep a copy, since the registry keys are left in place but are no longer used.

## FAQ
​
### Can I keep different button maps for Clip Studio Paint and Photoshop?

Yes. Each application profile stores its own button map, and the driver switches maps when the active window changes. Create a profile per app under Tools > Tabmate Settings.

### Why does the zoom rocker do nothing while a modifier key is held?

Held modifiers take priority over the rocker in 2026.3. Release the modifier, or bind the modifier to a button instead of holding a keyboard key.

### Where are my profiles stored after the 2026.3 update?

They live as JSON files in `%APPDATA%\ClipStudioTabmate\profiles\`. Copy that folder to move profiles to another Windows machine, then import them from the settings window.

### Does the Tabmate reconnect after the PC wakes from sleep?

Yes. The driver re-enumerates the device on wake and replug, and the tray icon shows the connection state while it reconnects.

## Notes

Clip Studio and Tabmate are trademarks of CELSYS, Inc. This driver is an independent Windows utility and is not affiliated with or endorsed by CELSYS. Clip Studio Paint is required for the default button map to target its brush, zoom, and undo controls.

<!-- m:84864f8dfa -->

