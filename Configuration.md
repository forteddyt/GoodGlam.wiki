# Configuration

Open the GoodGlam window with `/goodglam` (or by clicking the floating logo). Plugin configuration
lives on the **Settings** tab, while the **loves threshold** and the Eorzea Collection filters live
on the **Filters** tab. Every setting saves immediately. All settings persist across sessions.

## Core settings

These live on the **Settings** tab.

| Setting | Default | Notes |
|---|---|---|
| **Enable drop notifications** | On | Master switch. When off, GoodGlam never checks dropped items or logs drops. |
| **Show floating logo button** | On | Shows the small draggable in-game logo; click it to open the GoodGlam window. |
| **Cache lifetime (hours)** | 12 | How long a popularity result is reused before re-checking Eorzea Collection. Longer = fewer requests but slower to reflect new glamours. Clamped to **1-72** hours. |

**Restore Defaults** (on the Settings tab) reverts *every* GoodGlam setting (notifications,
threshold, cache, and all filters) to its default.

The **About** tab shows the plugin version, the logo, a link to the GitHub repository, and two
feedback buttons: **Report Bug** (opens GitHub's new-issue page with the bug-report form
pre-selected — see **[Troubleshooting](Troubleshooting)**) and **Suggest Feature** (opens the
new-issue page with the feature-request form pre-selected).

## What "popular" means

A dropped item counts as popular when **at least one glamour using it has >= the loves threshold**
loves on Eorzea Collection, evaluated against the **filtered** result set (see below). The default
threshold of 100 is a good starting point; raise it if you only care about standout glamours.

## Filters tab

These all live on the **Filters** tab. The **loves threshold** sits at the top and defines what
counts as *popular*; the Eorzea Collection filters below it narrow which glamours are considered.

| Setting | Default | Notes |
|---|---|---|
| **Loves threshold** | 100 | Minimum "loves" a glamour must have for a drop to count as *popular*. Higher = pickier. Clamped to >= 0. |

The Eorzea Collection filters mirror EC's own `/glamours` page and apply to **every** popularity
check.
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

**Reset filters** clears only the Eorzea Collection filters and keeps your loves threshold,
notifications, and cache settings.

## Where settings live

GoodGlam stores its configuration through Dalamud's plugin config system, and the drop history in a
separate `history.json` in the plugin's config directory. The two are independent, so clearing
history doesn't touch your settings (and vice versa).

## Next steps

- Review recorded drops in the **History** tab (**[Usage](Usage)**).
- Filters not behaving as expected? See **[Troubleshooting](Troubleshooting)** and
  **[Data transport](Data-Transport)**.
