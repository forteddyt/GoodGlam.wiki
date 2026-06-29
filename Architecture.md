# Architecture

GoodGlam turns a Need/Greed roll into a popularity verdict by bridging three identifier spaces and a
no-public-API website. This page maps the modules and the end-to-end flow. For build/test mechanics
see [Development](Development); for the Eorzea Collection networking specifics see
[Data transport](Data-Transport).

## End-to-end flow

```
NeedGreed addon appears
        |  (AddonLifecycle PostSetup / PostRefresh)
        v
LootWatcher --reads--> game Loot struct (FFXIVClientStructs)  -> rollable game item IDs
        |  de-duplicated per open window
        v
ItemResolver --Lumina Item sheet--> name + equipment slot   (non-gear items skipped)
        v
GlamPopularityService --per item+filter TTL cache--> IGlamSource
        v
EorzeaCollectionClient (IGlamSource)
        |  1. POST /gear/<slot>/search   game item ID --> EC item ID   (bridge)
        |  2. GET  /glamours?...orderBy=loves + active filter[...]     (top loves + name)
        |  HTTP delegated to IEcTransport
        v
verdict: top loves >= LovesThreshold?
        | yes
        v
HistoryNotifier (INotifier)
        |- append PopularDropRecord to NotificationHistoryStore (history.json, capped 500)
        \- raise NotificationState (the "unseen popular drop" flag)
        v
LogoWindow glows gold --(open history clears it)--> NotificationState.Clear()
```

## The three item-ID spaces

The single most important domain fact: the same item has **three unrelated IDs**, with **no
mathematical relation** between them - only lookup tables.

| ID | Example | Source | Used for |
|---|---|---|---|
| Game item ID (`XIVApiId`) | `25430` | SE `Item` sheet | what the **loot drop** reports; the universal join key |
| EC ID | `14930` | Eorzea Collection's own DB | EC's `filter[<slot>Piece]=` query param |
| Lodestone hash | `1821cb137de` | SE Lodestone | not needed by GoodGlam |

Conveniently, EC's `/gear/<slot>/search` endpoint returns **all three together**, so it doubles as
the game-ID <-> EC-ID bridge (match on the `XIVApiId` field). That's why item resolution is a two-step
EC call rather than a static table.

## Modules

### Loot (detection)
- **`LootWatcher`** - registers `AddonLifecycle` listeners for the `NeedGreed` addon
  (`PostSetup`/`PostRefresh` to scan, `PreFinalize` to reset). Reads `CSLoot.Instance()->Items`
  directly - no packet capture. De-duplicates items per open window. Honors the `Enabled` toggle.

### Glam (resolution + EC + orchestration)
- **`ItemResolver`** - game item ID -> name + equipment slot via the Lumina `Item` sheet; normalizes
  HQ and skips non-gear.
- **`GlamSlot`** - maps `EquipSlotCategory` to EC's slot, and to the `<key>Piece` filter param.
- **`EcFilterOptions`** - single source of truth for EC filter dimensions (value/label tables),
  shared by the query builder and the settings UI so they never drift.
- **`PopularityFilters`** - the persisted, global filter selection; yields the active `filter[...]`
  params and a stable cache **signature**.
- **`IGlamSource` / `EorzeaCollectionClient`** - builds the EC requests and parses loves + glamour
  name. Delegates the actual HTTP to `IEcTransport`.
- **`IEcTransport` / `EcTransport`** - the transport seam (managed-first with `curl.exe` fallback);
  see [Data transport](Data-Transport).
- **`GlamPopularityService`** - orchestration: resolve -> EC lookup -> verdict, with a per
  game-item-ID **+ filter-signature** TTL cache, then notify.

### History (notification)
- **`NotificationHistoryStore`** - JSON-backed, capped (500), newest-first store of
  `PopularDropRecord`s in `history.json`.
- **`HistoryNotifier`** (`INotifier`) - appends a record and raises the glow signal.
- **`NotificationState`** - the shared "unseen popular drop" flag: raised by the notifier, cleared
  when the history is opened.

### Windows (UI)
- **`ConfigWindow`** - ImGui settings UI (threshold, cache, filters).
- **`HistoryWindow`** - scrollable history with clickable EC glamour links and Clear.
- **`LogoWindow` / `LogoInteraction` / `NotificationGlow`** - the floating logo button, its
  click/drag handling, and the pulsing-glow animation driven by `NotificationState`.

### Plugin wiring
- **`Plugin`** - composition root: builds the services, registers windows and the `/goodglam`
  command, and wires Dalamud's UI hooks. **`Services`** is the Dalamud service locator.

## Key seam: `IGlamSource`

`IGlamSource` abstracts *where popularity data comes from*. Today it's the live, transport-backed
`EorzeaCollectionClient`. It could be swapped for a client that reads a pre-built static index
(see the static-index discussion in [Data transport](Data-Transport)) **without touching** the
loot/resolver/notify code - they only depend on the interface.

## Configuration & persistence

- Settings live in `Configuration` (`Version = 3`), saved via Dalamud's plugin config system.
- History lives in a separate `history.json`, so clearing history never affects settings.
- The active filter signature is part of the popularity cache key, so a filter change never serves a
  stale, differently-filtered result.
