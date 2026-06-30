# Configuration

Open the GoodGlam window with `/goodglam` (or by clicking the floating logo) and switch to the
**Settings** tab. Every setting saves immediately. All settings persist across sessions.

## Core settings

| Setting | Default | Notes |
|---|---|---|
| **Enable drop notifications** | On | Master switch. When off, GoodGlam never checks dropped items or logs drops. |
| **Show floating logo button** | On | Shows the small draggable in-game logo; click it to open the GoodGlam window. |
| **Loves threshold** | 100 | Minimum "loves" a glamour must have for a drop to count as *popular*. Higher = pickier. Clamped to >= 0. |
| **Cache lifetime (hours)** | 12 | How long a popularity result is reused before re-checking Eorzea Collection. Longer = fewer requests but slower to reflect new glamours. Clamped to **1-72** hours. |

**Restore Defaults** reverts *every* GoodGlam setting (notifications, threshold, cache, and all
filters) to its default.

At the bottom of the Settings tab is a small **Feedback** section with a **Report Bug** button. It
opens GitHub's new-issue page with the bug-report form pre-selected (see
**[Troubleshooting](Troubleshooting)**).

## What "popular" means

A dropped item counts as popular when **at least one glamour using it has >= the loves threshold**
loves on Eorzea Collection, evaluated against the **filtered** result set (see below). The default
threshold of 100 is a good starting point; raise it if you only care about standout glamours.

## Eorzea Collection filters

The filters mirror Eorzea Collection's own `/glamours` page and apply to **every** popularity check.
With everything left at its default, lookups behave exactly as if unfiltered - so you only need to
touch these if you want to narrow what counts.

The active filters are folded into the popularity **cache key**, so changing a filter is treated as a
fresh lookup rather than reusing a differently-filtered result.

| Filter | Default | Notes |
|---|---|---|
| **Gender** | All genders | Only count glamours shown for this character gender. |
| **Race** | All races | Multi-select; pick several or none for all. |
| **Intended for** | All | Only count glamours tagged for this role/job. |
| **Date submitted** | Any | Only count glamours submitted within this time window. |
| **Min / Max level to equip** | 1 / 100 | Restrict by item equip level. Min stays <= Max. |
| **Classification** | (none) | EC overall vibe tag (e.g. Cute, Cool, Sexy). |
| **Style** | (none) | EC style tag (e.g. Casual, Fantasy, Modern). |
| **Theme** | (none) | EC theme tag (e.g. Swimwear, Battle Gear, Royalty). |
| **Color** | (none) | EC dominant color tag. |
| **Exclude Mog Station** | Off | Ignore glamours using Mog Station (cash-shop) items. |
| **Exclude seasonal** | Off | Ignore glamours using limited seasonal event gear. |

**Reset filters** clears only the filters above and keeps your notifications, threshold, and cache
settings.

## Where settings live

GoodGlam stores its configuration through Dalamud's plugin config system, and the drop history in a
separate `history.json` in the plugin's config directory. The two are independent, so clearing
history doesn't touch your settings (and vice versa).

## Next steps

- Review recorded drops in the **History** tab (**[Usage](Usage)**).
- Filters not behaving as expected? See **[Troubleshooting](Troubleshooting)** and
  **[Data transport](Data-Transport)**.
