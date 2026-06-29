# Development

How to build GoodGlam and run its tests. GoodGlam is a .NET 10 / C# Dalamud plugin that builds and
runs on **both Windows and Linux**.

## Requirements

- **.NET 10 SDK** (Windows or Linux).
- The **Dalamud dev libraries**, referenced directly by the project. You supply them one of two ways:
  - restore them into the repo-root `.dalamud/` folder (Windows, below), or
  - point the `DALAMUD_HOME` environment variable at an existing dev-hooks folder (easiest on Linux).

The project references Dalamud assemblies with `<Private>false</Private>` (they're provided by the
Dalamud runtime in-game), so you do **not** redistribute them.

## Restore the Dalamud dev libraries (Windows)

```powershell
# from the repo root
New-Item -ItemType Directory -Force -Path .dalamud | Out-Null
curl.exe -L -o .dalamud/latest.zip https://goatcorp.github.io/dalamud-distrib/latest.zip
Expand-Archive -Path .dalamud/latest.zip -DestinationPath .dalamud -Force
```

`.dalamud/`, `bin/`, and `obj/` are gitignored.

## Build

```powershell
dotnet build src/GoodGlam/GoodGlam.csproj -c Release
```

The plugin (`GoodGlam.dll`) and manifest (`GoodGlam.json`) are emitted to `src/GoodGlam/bin/Release/`.

> Prefer your own XIVLauncher dev hooks? Set `DALAMUD_HOME` to that folder and it's used instead of
> `.dalamud/`.

## Build on Linux (XIVLauncher.Core)

You don't need Windows. Point `DALAMUD_HOME` at the dev hooks XIVLauncher.Core already keeps on disk:

```bash
export DALAMUD_HOME="$HOME/.xlcore/dalamud/Hooks/dev"
dotnet build src/GoodGlam/GoodGlam.csproj -c Release
```

Then load the built DLL as a dev plugin - see [Installation](Installation).

## Run the tests

The solution (`GoodGlam.slnx`) includes the plugin and the `GoodGlam.Tests` project (xUnit, with
FluentAssertions and FakeItEasy). The tests need the same Dalamud dev libs available (via `.dalamud/`
or `DALAMUD_HOME`) so the plugin types load.

```bash
# restore, build, and test the whole solution
dotnet restore GoodGlam.slnx
dotnet build   GoodGlam.slnx -c Release --no-restore
dotnet test    GoodGlam.slnx -c Release --no-build --settings coverlet.runsettings --results-directory TestResults
```

`coverlet.runsettings` configures coverage collection (Cobertura). The plugin exposes internals to
the test project via `InternalsVisibleTo("GoodGlam.Tests")`.

## CI & coverage

CI runs on `windows-latest` (`.github/workflows/ci.yml`): it restores the Dalamud dev libs, builds
and tests `GoodGlam.slnx`, then generates a coverage report with ReportGenerator. On `main` the HTML
report is published to GitHub Pages and a coverage badge is produced; on PRs the coverage summary is
posted as a sticky comment.

## Project layout

```
src/GoodGlam/
  Plugin.cs                      entry point, wiring, /goodglam command
  Services.cs                    Dalamud service locator
  Configuration.cs               persisted settings (version 3)
  Glam/GlamSlot.cs               EquipSlotCategory -> EC slot mapping
  Glam/ItemResolver.cs           game item ID -> name + slot (Lumina)
  Glam/EcFilterOptions.cs        EC filter value/label tables (shared by query builder + config UI)
  Glam/PopularityFilters.cs      active filter[...] params + cache signature
  Glam/EcTransport.cs            managed-first HttpClient w/ curl.exe fallback
  Glam/EorzeaCollectionClient.cs IGlamSource: EC request building + parsing
  Glam/GlamPopularityService.cs  orchestration + caching + notify
  History/NotificationHistory.cs persistent drop history store (JSON, capped)
  History/HistoryNotifier.cs     records drops + raises the logo glow signal
  History/NotificationState.cs   shared "unseen popular drop" flag
  Loot/LootWatcher.cs            NeedGreed addon hook + Loot struct read
  Windows/ConfigWindow.cs        settings UI
  Windows/HistoryWindow.cs       scrollable popular-drop history
  Windows/LogoWindow.cs          floating logo button
  Windows/LogoInteraction.cs     logo click/drag handling
  Windows/NotificationGlow.cs    the pulsing-glow animation
tests/GoodGlam.Tests/            xUnit tests mirroring the src layout
```

See **[Architecture](Architecture)** for how these fit together and **[Contributing](Contributing)**
for conventions and the PR flow.
