# Configuration

Open the GoodGlam window with `/goodglam` (or by clicking the floating logo). Plugin configuration
lives on the **Settings** tab, while the **loves threshold**, the **gear-slot** controls, and the
Eorzea Collection filters live on the **Filters** tab. Every setting saves immediately. All settings
persist across sessions.

## Core settings

These live on the **Settings** tab.

| Setting | Default | Notes |
|---|---|---|
| **Enable drop notifications** | On | Master switch. When off, GoodGlam never checks dropped items or logs drops. |
| **Show floating logo button** | On | Shows the small draggable in-game logo; click it to open the GoodGlam window. |
| **Per-slot loves thresholds** | Off | Advanced. When on, each gear slot uses its own loves threshold (set in the Filters tab's **Gear slots** section) instead of the single master threshold. |
| **Cache lifetime (hours)** | 12 | How long a popularity result is reused before re-checking Eorzea Collection. Longer = fewer requests but slower to reflect new glamours. Clamped to **1-72** hours. |

**Reset Settings** (on the Settings tab) reverts just the Settings-tab controls to their defaults:
the floating logo, drop notifications, the Per-slot loves thresholds mode, and the cache lifetime.
The loves threshold, gear slots, and Eorzea Collection filters are reset separately by **Reset
filters** on the Filters tab.

The **About** tab shows the plugin version, the logo, a link to the GitHub repository, and two
feedback buttons: **Report Bug** (opens GitHub's new-issue page with the bug-report form
pre-selected — see **[Troubleshooting](Troubleshooting)**) and **Suggest Feature** (opens the
new-issue page with the feature-request form pre-selected).

## What "popular" means

A dropped item counts as popular when **at least one glamour using it has >= the loves threshold**
loves on Eorzea Collection, evaluated against the **filtered** result set (see below). The default
threshold of 100 is a good starting point; raise it if you only care about standout glamours.

With **Per-slot loves thresholds** on (toggled on the **Settings** tab), "the loves threshold" means
*that slot's* threshold instead of the single master value.

## Filters tab

The **Filters** tab is laid out top-to-bottom as: the **Eorzea Collection filters** (which narrow
*which* glamours are considered), then a dedicated **Popularity thresholds** subsection (the **loves
threshold** and the **Gear slots** grid, which decide the *verdict*), and finally a tab-wide **Reset
filters** button.

### Eorzea Collection filters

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

### Popularity thresholds

Below the filters, this subsection decides *how popular* a glamour must be — and which slots are
analysed at all.

| Setting | Default | Notes |
|---|---|---|
| **Loves threshold** | 100 | Minimum "loves" a glamour must have for a drop to count as *popular*. Higher = pickier. Clamped to >= 0. Hidden while **Per-slot loves thresholds** (Settings tab) is on. |

#### Gear slots

Laid out as a **two-column grid mirroring the in-game equipment window**:

```
[ Main Hand ]
[ Head ]   [ Off Hand ]
[ Body ]   [ Ears ]
[ Hands ]  [ Neck ]
[ Legs ]   [ Wrists ]
[ Feet ]   [ Rings ]
```

The left column is the gear pieces and the right column the accessories; Main Hand sits alone on the
first row. (Ring 1 and Ring 2 are bundled into a single **Rings** slot, and there is no facewear slot
— facewear isn't a glamour category on Eorzea Collection.)

- **Slot checkbox** — uncheck a slot to **skip its drops entirely**: an ignored slot is skipped
  *before* any Eorzea Collection lookup and is **never logged**. Ignoring a slot mid-session takes
  effect on the next roll. **Default: every slot enabled** (identical to before — nothing ignored).
- **Per-slot threshold** — when **Per-slot loves thresholds** (Settings tab) is on, the single
  master **Loves threshold** above is hidden and each **enabled** slot shows its **own** loves
  threshold to the right of its checkbox. This lets you be pickier about some slots than others.
  Until you edit a slot's value it **falls back to the master threshold**, so turning the toggle on
  changes nothing until you adjust individual slots. Turning it back off restores the single master
  threshold for every slot.

**Reset filters** (at the bottom of the tab) resets everything on the Filters tab: the Eorzea
Collection filters, the **loves threshold**, and the Gear slots settings (re-enabling every slot and
clearing per-slot thresholds). It leaves the Settings-tab controls alone — notifications, cache, and
the **Per-slot loves thresholds** toggle.

## Where settings live

GoodGlam stores its configuration through Dalamud's plugin config system, and the drop history in a
separate `history.json` in the plugin's config directory. The two are independent, so clearing
history doesn't touch your settings (and vice versa).

## Next steps

- Review recorded drops in the **History** tab (**[Usage](Usage)**).
- Filters not behaving as expected? See **[Troubleshooting](Troubleshooting)** and
  **[Data transport](Data-Transport)**.
