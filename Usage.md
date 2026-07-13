# Usage

Once **GoodGlam** is loaded (see [Installation](Installation)), it works automatically: open a
Need/Greed/Pass roll window and any rollable item **in a slot you're analysing** that appears in a
popular Eorzea Collection glamour is recorded for you. (You can turn individual gear slots off on the
**Filters** tab — see [Configuration](Configuration).)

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

- the FFXIV **equipment piece** (such as Body, Hands, or Main Hand),
- the **loves count** for the currently selected glamour,
- the **item name**,
- a small **image icon** whose **hover reveals a preview** of the selected glamour's cover image,
- the currently selected glamour **rank**, and
- a **clickable glamour name** that opens that selected glamour's Eorzea Collection page in your
  browser.

GoodGlam keeps up to the **top 10 glamours** for each drop. While hovering the image icon, **left-click**
to move to the next rank and **right-click** to move to the previous rank. The preview header shows
the current rank and both controls; an unavailable direction is greyed out at rank 1 or the final
available rank. Navigation does not wrap around. Changing rank also updates the row's loves count,
glamour name/link, and cover image, and the selected rank persists across game sessions.

Use a row's **View** action to open **Drop Details** over the GoodGlam window. The details show when
the drop was detected and the duty where it appeared; if the duty could not be resolved, it is shown
as **Unknown**. Press **Escape**, use **Close**, click outside the details, or switch to another
GoodGlam tab to close the details without closing GoodGlam.

Preview images begin loading on the first hover. GoodGlam preloads nearby ranks, keeps up to five
image loads active at once, and extends the loaded range as you click forward or backward. If you
quickly move between several rows, pending images for the most recently hovered row are prioritized;
loads already in progress are allowed to finish. Drops where a selected glamour has no cover image
show **No preview available**, but you can still click through its other ranked glamours.

History and each row's selected rank **persist across game sessions** (they are stored on disk,
capped at the most recent 500 entries). Use **Clear** to empty it.

### Filters tab

The **Filters** tab reads top-to-bottom: the full **Eorzea Collection filter set** — Gender, Race,
Intended for, Date submitted, Min/Max level, Classification, Style, Theme, Color, Exclude Mog
Station, and Exclude seasonal — then a dedicated **Popularity thresholds** subsection (the **loves
threshold** and the **Gear slots** grid), and finally a **Reset filters** button that resets every
Filters-tab control (the EC filters, the loves threshold, and the Gear slots settings) while leaving
the Settings-tab **Per-slot loves thresholds** toggle alone.

In the **Gear slots** section — a two-column grid mirroring the in-game equipment window — you can
**uncheck any slot** to skip its drops entirely: an ignored slot is skipped before any Eorzea
Collection lookup and is never logged (default: every slot enabled). When the advanced **Per-slot
loves thresholds** toggle (on the **Settings** tab) is on, each enabled slot shows its own loves
threshold, so you can be pickier about some slots than others. These all apply to every popularity
check; see **[Configuration](Configuration)** for the full list.

### Settings tab

Plugin configuration only: toggle the floating logo, the drop-notification master switch, the
advanced **Per-slot loves thresholds** mode, and the **cache lifetime**, plus **Reset Settings**
(which reverts just these Settings-tab controls; the loves threshold, gear slots, and filters are
reset by **Reset filters** on the Filters tab). See **[Configuration](Configuration)** for the full
list.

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
