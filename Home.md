# GoodGlam wiki

**GoodGlam** is a [Dalamud](https://github.com/goatcorp/Dalamud) plugin for **FINAL FANTASY XIV**
that watches the **Need/Greed/Pass roll window** and tells you when a rollable drop is used in a
*popular* glamour on [Eorzea Collection](https://ffxiv.eorzeacollection.com/glamours) - so you can
decide whether an unassuming dungeon/trial/raid drop is actually worth rolling on.

> ⚠️ **Third-party tools violate Square Enix's Terms of Service. Use at your own risk.**

This wiki is the home for GoodGlam's documentation. The [README](https://github.com/forteddyt/GoodGlam)
stays the project's entry point; everything deeper lives here.

## User guide

Start here if you just want to run the plugin.

- **[Installation](Installation)** - requirements and installing GoodGlam from Stable/Testing channels or as a local build (Windows & Linux).
- **[Usage](Usage)** - commands, the GoodGlam window (History, Filters, Settings, and About tabs), the floating logo, and what the glow means.
- **[Configuration](Configuration)** - the loves threshold, cache lifetime, and the Eorzea Collection filters.
- **[Troubleshooting](Troubleshooting)** - nothing showing up? Start here.

## Developer guide

Start here if you want to build, modify, or contribute to GoodGlam.

- **[Development](Development)** - building on Windows/Linux, running the tests, CI & coverage.
- **[Architecture](Architecture)** - module map, the data-source seam, and the end-to-end flow.
- **[Data transport](Data-Transport)** - why GoodGlam talks to Eorzea Collection the way it does.
- **[Contributing](Contributing)** - conventions, testing expectations, and the PR flow.

## How it works (in brief)

1. When the loot window (called '`NeedGreed` addon' in-game) appears, GoodGlam reads each rollable item ID from the game's `Loot`
   struct (via FFXIVClientStructs) - no packet capture.
2. Each item is resolved to a name + equipment slot from the game's data sheets (Lumina).
3. The game item ID is bridged to Eorzea Collection's own item ID via EC's gear search endpoint.
4. EC's glamour listing is queried sorted by loves, and the top glamour's love count is read.
5. If a glamour using the item has **>= the configured loves threshold** (default **100**), the drop
   is recorded in a persistent history and the floating logo glows gold until you open it.

See **[Architecture](Architecture)** for the full flow and **[Data transport](Data-Transport)** for
the Eorzea Collection specifics.
