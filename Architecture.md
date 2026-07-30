# Architecture

GoodGlam turns a Need/Greed/Pass roll into a popularity verdict by bridging three identifier spaces and a
no-public-API website. This page maps the components and the end-to-end flow at a high level. For
build/test mechanics see [Development](Development); for the Eorzea Collection networking specifics
see [Data transport](Data-Transport).

## End-to-end flow

```
        Need/Greed/Pass roll window opens
                    │
                    ▼
        ┌───────────────────────┐
        │  read rollable items  │   Loot detection (no packet capture)
        └───────────┬───────────┘
                    ▼
        ┌───────────────────────┐
        │  resolve name + slot  │   game data sheets; non-gear skipped
        └───────────┬───────────┘
                    ▼
        ┌───────────────────────┐        ┌──────────────────────┐
        │   popularity lookup   │───────▶│      IGlamSource     │
        │  (cached per item +   │        │  Eorzea Collection   │
        │   active filters)     │◀───────│  via IEcTransport    │
        └───────────┬───────────┘        └──────────────────────┘
                    ▼
            loves >= threshold? ──no──▶ ignore
                    │ yes
                    ▼
        ┌───────────────────────────────────────────┐
        │  record drop + raise "unseen drop" signal  │   History / notification
        └───────────────────┬───────────────────────┘
                            ▼
        floating logo glows gold ──(opening the window clears it)──▶ glow off
```

## The three item-ID spaces

The single most important domain fact: the same item has **three unrelated IDs**, with **no
mathematical relation** between them - only lookup tables.

| ID | Example | Source | Used for |
|---|---|---|---|
| Game item ID (`XIVApiId`) | `25430` | SE `Item` sheet | what the **loot drop** reports; the universal join key |
| EC ID | `14930` | Eorzea Collection's own DB | EC's item filter query param |
| Lodestone hash | `1821cb137de` | SE Lodestone | not needed by GoodGlam |

Conveniently, EC's gear search endpoint returns **all three together**, so it doubles as the
game-ID <-> EC-ID bridge (match on the `XIVApiId` field). That's why item resolution is a two-step EC
call rather than a static table.

## Components

GoodGlam is organized into a few cohesive layers (one source folder each). These are high-level
hints, not an exhaustive map - read the code for the current detail.

- **Loot detection** - hooks the Need/Greed/Pass roll window and reads the rollable items as they appear
  (no packet capture), de-duplicated by each drop's chest-slot identity so it stays deduplicated across a
  window close/reopen while genuinely new drops still register.
- **Glam / Eorzea Collection integration** - resolves each item to a name and slot, captures up to
  ten ranked glamours from Eorzea Collection, applies your filters, caches the result, and uses rank
  1's loves count to decide whether the item clears your threshold.
- **History / notification** - keeps a persistent, capped history of popular drops, including each
  row's ranked glamours and selected rank, plus a shared "unseen popular drop" signal that drives the
  logo glow.
- **UI** - the single GoodGlam window (History, Filters, Settings, and About tabs) and the floating logo.
- **Plugin wiring** - the composition root that builds these pieces, registers the `/goodglam`
  command, and connects Dalamud's UI hooks.

## Key seams

Two interfaces keep the design swappable, so the detection and notification layers never depend on a
concrete data source or HTTP mechanism:

- **`IGlamSource`** abstracts *where popularity data comes from*. Today it's the live, transport-backed
  Eorzea Collection client; it could be swapped for a client that reads a pre-built static index (see
  the static-index discussion in [Data transport](Data-Transport)) without touching the
  loot/resolver/notify code.
- **`IEcTransport`** abstracts *how Eorzea Collection is reached* (a single in-process
  `HttpClient`, on every platform). See [Data transport](Data-Transport) for why EC needs care.

## Configuration & persistence

- Settings are saved via Dalamud's plugin config system.
- The drop history and each row's selected glamour rank live in a separate JSON file, so clearing
  history never affects settings.
- The active filter selection is folded into the popularity cache key, so a filter change never serves
  a stale, differently-filtered result.

Cover images remain in a bounded in-memory UI cache: a 20-entry least-recently-used working set plus
at most five active loads. Hovering a Preview icon submits a nearby-rank preload batch; pending work
is reprioritized toward the most recently hovered row without cancelling downloads that have already
started.
