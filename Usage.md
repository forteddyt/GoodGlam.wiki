# Usage

Once **GoodGlam** is loaded (see [Installation](Installation)), it works automatically: open a
Need/Greed/Pass roll window and any rollable item that appears in a popular Eorzea Collection glamour is
recorded for you.

## Commands

| Command | What it does |
|---|---|
| `/goodglam` | Open (toggle) the **GoodGlam window**, landing on the **History** tab. |
| `/goodglam config` | Open the GoodGlam window (alias: `/goodglam settings`, `/goodglam history`). Settings and Filters are tabs within it. |
| `/goodglam history` | Open the GoodGlam window (same as `/goodglam` with no argument). |

### Debug commands

These are handy for testing without waiting for a real drop. Output goes to the Dalamud log
(`/xllog`).

| Command | What it does |
|---|---|
| `/goodglam dump` | Log the items currently in the open Need/Greed/Pass window. |
| `/goodglam check <itemId>` | Simulate a drop for a numeric **game item ID** and run the full popularity check. |
| `/goodglam glow` | Force the logo glow on (bypasses the Eorzea Collection lookup) to verify the animation. |
| `/goodglam reset` | Clear the seen-loot dedup set so the same open loot re-dispatches (repeat testing). |

## The GoodGlam window

GoodGlam presents a **single window with four tabs**: **History**, **Filters**, **Settings**, and
**About**. Every entry point (the slash command, the Dalamud config gear, and the floating logo)
opens this window on the **History** tab; switch to the others via the tab bar.

### History tab

Qualifying drops are logged to a **persistent, scrollable history** (newest first). Each row shows:

- the **timestamp** of the drop,
- the **item name**,
- the **top loves count** for the most-loved glamour using it, and
- a **clickable glamour name** that opens the Eorzea Collection page in your browser.

History **persists across game sessions** (it is stored on disk, capped at the most recent 500
entries). Use **Clear** to empty it.

### Filters tab

The **loves threshold** (what counts as *popular*) sits at the top, followed by the full **Eorzea
Collection filter set** — Gender, Race, Intended for, Date submitted, Min/Max level, Classification,
Style, Theme, Color, Exclude Mog Station, and Exclude seasonal — plus a **Reset filters** button that
clears only the EC filters (not the loves threshold). These apply to every popularity check; see
**[Configuration](Configuration)** for the full list.

### Settings tab

Plugin configuration only: toggle the floating logo, the drop-notification master switch, and the
**cache lifetime**, plus **Restore Defaults** (which resets every setting *and* all filters). See
**[Configuration](Configuration)** for the full list.

### About tab

Shows the plugin **version**, the GoodGlam **logo**, a clickable link to the **GitHub repository**,
and two feedback buttons: **Report Bug** (opens GitHub's new-issue page with the bug-report form
pre-selected — see **[Troubleshooting](Troubleshooting)**) and **Suggest Feature** (opens the
new-issue page with the feature-request form pre-selected, for enhancement ideas).

## The floating logo & the glow

A small **GoodGlam logo** floats in-game (you can drag it; toggle visibility and lock it from
the [Settings](Configuration) tab).

When a qualifying drop is detected, the logo lights up with a **pulsing golden glow**. The glow is a
"you have an unseen popular drop" signal - it stays lit until you **open the GoodGlam window** (by
any path: `/goodglam` or clicking the logo), which lands on the History tab and clears it.

This means a popular drop is never lost to a missed toast: even if you step away, the glow waits for
you and the drop is still in the history when you come back.

## Typical flow

1. Enter a dungeon/trial/raid and reach a **Need/Greed/Pass** roll.
2. If an item in the window is used in a glamour at or above your **loves threshold**, the logo
   glows gold and the drop is added to the history.
3. Click the logo (or run `/goodglam`) to review the drop and follow the glamour link before you
   decide how to roll.

## Next steps

- Tune what counts as "popular" in the **Settings** tab and narrow results in the **Filters** tab
  (**[Configuration](Configuration)**).
- Not seeing drops you expect? See **[Troubleshooting](Troubleshooting)**.
