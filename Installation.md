# Installation

GoodGlam is a **dev plugin**: it isn't distributed through the official Dalamud plugin repository, so
you install it by pointing Dalamud at a locally built `GoodGlam.dll`.

> ⚠️ Third-party tools violate Square Enix's Terms of Service. Use at your own risk.

If you want to build the DLL yourself, see **[Development](Development)**. This page assumes you
already have a built `GoodGlam.dll` (from a CI artifact or your own build).

## Requirements

- **FINAL FANTASY XIV** launched through **XIVLauncher** (Windows) or **XIVLauncher.Core** (Linux),
  with **Dalamud** enabled.
- A built `GoodGlam.dll`. Building it requires the **.NET 10 SDK** - see [Development](Development).

GoodGlam builds and runs on **both Windows and Linux**.

## Load the dev plugin (Windows)

1. In-game, open Dalamud settings: type `/xlsettings`.
2. Go to **Experimental** -> **Dev Plugin Locations**.
3. Add the full path to your built `GoodGlam.dll`.
4. Open the plugin installer (`/xlplugins`) -> **Dev Tools** / installed plugins, and enable
   **GoodGlam**.

## Load the dev plugin (Linux / XIVLauncher.Core)

The steps are the same - XIVLauncher.Core maps your home directory into the Wine prefix, so a native
Linux path to `GoodGlam.dll` works directly:

1. `/xlsettings` -> **Experimental** -> **Dev Plugin Locations**.
2. Add the **Linux path** to the built `GoodGlam.dll`.
3. Enable **GoodGlam** in the plugin installer.

> 💡 On Linux GoodGlam reaches Eorzea Collection with the in-process HTTP client and does **not**
> need `curl.exe`. See **[Data transport](Data-Transport)** for why.

## Verify it loaded

- Run `/goodglam` - the **GoodGlam window** should open on the **History** tab (empty until a popular drop is recorded).
- Switch to the **Settings** tab in that window to adjust configuration.
- A small floating **GoodGlam logo** appears in-game (toggle it from the Settings tab).

If any of these don't appear, check the Dalamud log (`/xllog`) for a `GoodGlam loaded.` line and see
**[Troubleshooting](Troubleshooting)**.

## Next steps

- Learn the controls in **[Usage](Usage)**.
- Tune what counts as "popular" in **[Configuration](Configuration)**.
