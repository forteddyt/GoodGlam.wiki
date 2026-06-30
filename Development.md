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

The solution (`GoodGlam.slnx`) includes the plugin and two test projects:

- **`GoodGlam.Tests`** - the offline **unit** suite (xUnit, FluentAssertions, FakeItEasy). Fully
  deterministic; every external seam is faked.
- **`GoodGlam.IntegrationTests`** - **live end-to-end** tests that drive the real
  `EorzeaCollectionClient` against Eorzea Collection (the system-level half of the pipeline:
  `EC bridge -> popularity -> notify`, reusing the same orchestration `/goodglam check` runs).

Both need the same Dalamud dev libs available (via `.dalamud/` or `DALAMUD_HOME`) so the plugin
types load.

```bash
# restore, build, and run the unit suite (offline, deterministic)
dotnet restore GoodGlam.slnx
dotnet build   GoodGlam.slnx -c Release --no-restore
dotnet test    tests/GoodGlam.Tests/GoodGlam.Tests.csproj -c Release --no-build --settings coverlet.runsettings --results-directory TestResults

# run the live integration suite (requires internet access to Eorzea Collection)
dotnet test    tests/GoodGlam.IntegrationTests/GoodGlam.IntegrationTests.csproj -c Release --no-build --settings coverlet.runsettings --results-directory TestResults
```

`coverlet.runsettings` configures coverage collection (Cobertura) and filters it to the `[GoodGlam]*`
assembly, so **both** suites contribute to the same merged coverage report (the integration tests
cover the live EC client and transport). The plugin exposes internals to the test projects via
`InternalsVisibleTo`.

### About the integration tests

- They start one seam **below** the Lumina item-resolution step (`game item ID -> name/slot`), which
  needs FFXIV game data and can't run in CI. From a known game item ID they exercise the real EC
  bridge, the loves scrape, and the notify threshold.
- They are **blocking and live**: a sustained EC outage fails the build. To absorb transient blips
  they retry with backoff, run serially (one xUnit collection), and a reachability probe fails fast
  with a clear message when EC can't be reached at all.
- The **resolve** half is verified **manually in-game**: with the plugin loaded, run
  `/goodglam check <itemId>` (a numeric game item ID) and confirm the logged resolved name/slot,
  EC bridge, and loves outcome. Lower `LovesThreshold` first if you want a history entry logged.

## CI & coverage

CI runs on `windows-latest` (`.github/workflows/ci.yml`): it restores the Dalamud dev libs, builds
`GoodGlam.slnx`, then runs the **unit** suite and the **live integration** suite as separate
(blocking) steps so a failure is attributable to one or the other. Both write coverage into the same
`TestResults/` dir, which ReportGenerator merges into one report. On `main` the HTML report is
published to GitHub Pages and a coverage badge is produced; on PRs the coverage summary is posted as
a sticky comment.

## Project layout (high level)

The repository keeps a simple top-level shape:

- **`src/GoodGlam/`** - the plugin. Its code is grouped by concern into a handful of folders:
  loot detection, Eorzea Collection integration, history/notification, and the ImGui windows, plus
  the plugin entry point that wires them together.
- **`tests/GoodGlam.Tests/`** - the xUnit unit suite, mirroring the `src/` layout (offline, faked).
- **`tests/GoodGlam.IntegrationTests/`** - live end-to-end tests against Eorzea Collection.
- **`GoodGlam.slnx`** - the solution tying the two projects together.

For how these pieces fit together conceptually, see **[Architecture](Architecture)**; for conventions
and the PR flow, see **[Contributing](Contributing)**.
