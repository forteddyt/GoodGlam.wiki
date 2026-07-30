# Installation

There are two ways to install GoodGlam:

- **Custom plugin repository (Stable + Testing channels)** - the easiest: point Dalamud at GoodGlam's
  repository URL and install/update it like any other plugin. **Recommended for most users.**
- **Local build from a built DLL** - build it yourself (or grab a CI artifact) and load the
  `GoodGlam.dll` directly. See [Development](Development) to build it.

GoodGlam is **not** (yet) in the official Dalamud plugin repository.

> ⚠️ Third-party tools violate Square Enix's Terms of Service. Use at your own risk.

## Requirements

- **FINAL FANTASY XIV** launched through **XIVLauncher** (Windows) or **XIVLauncher.Core** (Linux),
  with **Dalamud** enabled.

GoodGlam builds and runs on **both Windows and Linux**.

## Install via custom repository (recommended)

1. In-game, open Dalamud settings: type `/xlsettings`.
2. Go to the **Experimental** tab.
3. Under **Custom Plugin Repositories**, paste this URL into an empty row and click the **+** button:

   ```
   https://forteddyt.github.io/GoodGlam/repo.json
   ```

4. Click **Save and Close** (the save/reload icon).
5. Open the plugin installer (`/xlplugins`), search for **GoodGlam**, and click **Install**.

Updates then arrive automatically like any other plugin whenever a new release is published.

### Stable vs. Testing builds

GoodGlam publishes two channels through that one URL:

- **Stable** - the default. Cut manually by the maintainer; this is what you get out of the box.
- **Testing** - a rolling build updated on every change merged to `main`, for trying the latest
  work early. To receive it, in `/xlsettings` -> **Experimental** enable **Get plugin testing
  builds**, then update GoodGlam from the installer. Turn it off to return to the stable channel.

> 💡 GoodGlam reaches Eorzea Collection with an in-process HTTP client on every platform - native
> Windows, Wine and Linux alike - with no external tools required. See
> **[Data transport](Data-Transport)** for the details.

## Load a local build DLL (alternative)

If you'd rather build GoodGlam yourself, see **[Development](Development)** for how to produce
`GoodGlam.dll`, then load it directly through Dalamud's **Dev Plugin Locations**.

### Windows

1. In-game, open Dalamud settings: type `/xlsettings`.
2. Go to **Experimental** -> **Dev Plugin Locations**.
3. Add the full path to your built `GoodGlam.dll`.
4. Open the plugin installer (`/xlplugins`) -> **Dev Tools** / installed plugins, and enable
   **GoodGlam**.

### Linux / XIVLauncher.Core

The steps are the same - XIVLauncher.Core maps your home directory into the Wine prefix, so a native
Linux path to `GoodGlam.dll` works directly:

1. `/xlsettings` -> **Experimental** -> **Dev Plugin Locations**.
2. Add the **Linux path** to the built `GoodGlam.dll`.
3. Enable **GoodGlam** in the plugin installer.

## Verify it loaded

- Run `/goodglam` - the **GoodGlam window** should open on the **History** tab (empty until a popular drop is recorded).
- Switch to the **Settings** tab in that window to adjust configuration.
- A small floating **GoodGlam logo** appears in-game (toggle it from the Settings tab).

If any of these don't appear, check the Dalamud log (`/xllog`) for a `GoodGlam loaded.` line and see
**[Troubleshooting](Troubleshooting)**.

## Next steps

- Learn the controls in **[Usage](Usage)**.
- Tune what counts as "popular" in **[Configuration](Configuration)**.
