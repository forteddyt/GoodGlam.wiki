# Usage

Once **GoodGlam** is loaded (see [Installation](Installation)), it works automatically: open a
Need/Greed/Pass roll window and any rollable item that appears in a popular Eorzea Collection glamour is
recorded for you.

## Commands

| Command | What it does |
|---|---|
| `/goodglam` | Open (toggle) the **history window** - the browsable list of popular drops. |
| `/goodglam config` | Open the **settings window** (alias: `/goodglam settings`). |
| `/goodglam history` | Open the history window (same as `/goodglam` with no argument). |

### Debug commands

These are handy for testing without waiting for a real drop. Output goes to the Dalamud log
(`/xllog`).

| Command | What it does |
|---|---|
| `/goodglam dump` | Log the items currently in the open Need/Greed/Pass window. |
| `/goodglam check <itemId>` | Simulate a drop for a numeric **game item ID** and run the full popularity check. |
| `/goodglam glow` | Force the logo glow on (bypasses the Eorzea Collection lookup) to verify the animation. |

## The history window

Qualifying drops are logged to a **persistent, scrollable history** (newest first). Each row shows:

- the **timestamp** of the drop,
- the **item name**,
- the **top loves count** for the most-loved glamour using it, and
- a **clickable glamour name** that opens the Eorzea Collection page in your browser.

History **persists across game sessions** (it is stored on disk, capped at the most recent 500
entries). Use **Clear** to empty it.

## The floating logo & the glow

A small **GoodGlam logo** floats in-game (you can drag it; toggle visibility and lock it from
[settings](Configuration)).

When a qualifying drop is detected, the logo lights up with a **pulsing golden glow**. The glow is a
"you have an unseen popular drop" signal - it stays lit until you **open the history** (by any path:
`/goodglam`, the settings button, or clicking the logo), then clears.

This means a popular drop is never lost to a missed toast: even if you step away, the glow waits for
you and the drop is still in the history when you come back.

## Typical flow

1. Enter a dungeon/trial/raid and reach a **Need/Greed/Pass** roll.
2. If an item in the window is used in a glamour at or above your **loves threshold**, the logo
   glows gold and the drop is added to the history.
3. Click the logo (or run `/goodglam`) to review the drop and follow the glamour link before you
   decide how to roll.

## Next steps

- Tune what counts as "popular" and filter by EC criteria in **[Configuration](Configuration)**.
- Not seeing drops you expect? See **[Troubleshooting](Troubleshooting)**.
