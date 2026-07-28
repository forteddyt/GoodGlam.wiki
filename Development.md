# Development

How to build GoodGlam and run its tests. GoodGlam is a .NET 10 / C# Dalamud plugin that builds and
runs on **both Windows and Linux**.

## Requirements

- **.NET 10 SDK** (Windows or Linux).
- The **Dalamud dev libraries**. The plugin project uses the **`Dalamud.NET.Sdk`**, which resolves
  them automatically from the XIVLauncher dev-hooks folder for your OS, or from the `DALAMUD_HOME`
  environment variable if set. You supply them one of two ways:
  - have XIVLauncher installed so the SDK finds its dev hooks at the OS-default path, or
  - point the `DALAMUD_HOME` environment variable at a dev-hooks folder (easiest on Linux, and how
    you'd use a `.dalamud/` folder you restore yourself - see below).

The project references Dalamud assemblies with `Private=false` (supplied by the SDK; they're provided
by the Dalamud runtime in-game), so you do **not** redistribute them.

`src/GoodGlam/packages.lock.json` is committed so the no-internet official (Plogon/D17) build can
restore from a pre-fetched package cache. If you change the plugin's NuGet dependencies, re-run
`dotnet restore` and commit the updated lockfile.

## Restore the Dalamud dev libraries into `.dalamud/` (optional)

If you don't have XIVLauncher installed (e.g. CI), download the dev libraries and point
`DALAMUD_HOME` at them:

```powershell
# from the repo root
New-Item -ItemType Directory -Force -Path .dalamud | Out-Null
curl.exe -L -o .dalamud/latest.zip https://goatcorp.github.io/dalamud-distrib/latest.zip
Expand-Archive -Path .dalamud/latest.zip -DestinationPath .dalamud -Force
$env:DALAMUD_HOME = "$PWD\.dalamud"
```

`.dalamud/`, `bin/`, and `obj/` are gitignored.

## Build

```powershell
dotnet build src/GoodGlam/GoodGlam.csproj -c Release
```

A **Release** build runs **DalamudPackager** (bundled by the SDK) and emits the plugin
(`GoodGlam.dll`), the **manifest** (`GoodGlam.json`), and the packaged **`GoodGlam/latest.zip`** to
`src/GoodGlam/bin/Release/`. A Debug build emits the manifest but no zip. The zip is clean - the
Dalamud-provided assemblies are `Private=false`, so only GoodGlam's own files are bundled.

> Prefer your own XIVLauncher dev hooks? The SDK uses them automatically at the OS-default path; set
> `DALAMUD_HOME` only to override that (e.g. to a restored `.dalamud/`).

## Build on Linux (XIVLauncher.Core)

You don't need Windows. The SDK finds the dev hooks XIVLauncher.Core keeps on disk automatically, or
set `DALAMUD_HOME` explicitly:

```bash
export DALAMUD_HOME="$HOME/.xlcore/dalamud/Hooks/dev"
dotnet build src/GoodGlam/GoodGlam.csproj -c Release
```

Then load the built DLL as a local build (via Dalamud's Dev Plugin Locations) - see
[Installation](Installation).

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
  they retry with capped exponential backoff **plus jitter** (8 attempts, ~67-90s of backoff under a
  150s wall-clock budget - see `RetryPolicy` in `LiveEc.cs`), run serially (one xUnit collection),
  and a reachability probe gates the suite so an unreachable EC fails once, up front.
- **When the probe fails it posts a post-mortem**, not just "unreachable": it re-probes with a
  diagnostic request that keeps the status line and Cloudflare headers (`cf-ray`, `cf-mitigated`)
  plus a body snippet, and names the cause when it recognises one. The plugin's transport collapses
  every failure to `null` by design, so without this the assertion message can't tell a Cloudflare
  bot challenge apart from an EC outage or a real bridge regression.
- **The most common red build is not a regression.** Eorzea Collection's Cloudflare edge serves a
  managed bot challenge (HTTP 403 + `cf-mitigated: challenge` + a "Just a moment..." body) to some
  GitHub-hosted runner egress IPs. It hits every transport alike - in-process HTTP and `curl.exe`
  are challenged identically, because this is IP reputation rather than a TLS fingerprint - and the
  same request succeeds from a residential IP. The backoff window above absorbs the short episodes;
  for a longer one, **re-run the job**, which usually lands on a different runner IP.
- The harness itself (`Harness/`) is covered by ordinary offline tests that sit **outside** the
  live-EC collection, so they still pass - and stay trustworthy - while EC is blocking us.
- The **resolve** half is verified **manually in-game**: with the plugin loaded, run
  `/goodglam check <itemId>` (a numeric game item ID) and confirm the logged resolved name/slot,
  EC bridge, and loves outcome. Lower `LovesThreshold` first if you want a history entry logged.

## CI & coverage

CI runs on `windows-latest` (`.github/workflows/ci.yml`). The build/package steps live in a shared
composite action (`.github/actions/build-plugin`) reused by the release workflow so the two never
drift: it restores the Dalamud dev libs into `.dalamud/` and points `DALAMUD_HOME` at it so the SDK
resolves them, builds `GoodGlam.slnx`, and **verifies the packaged output** (asserts the manifest +
`latest.zip` exist and the zip is clean). CI then uploads that package as the `goodglam` artifact,
runs the **unit** suite and the **live integration** suite as separate (blocking) steps so a failure
is attributable to one or the other. Both write coverage into the same `TestResults/` dir, which
ReportGenerator merges into one report. On `main` the HTML report is published to GitHub Pages and a
coverage badge is produced; on PRs the coverage summary is posted as a sticky comment.

A separate lightweight `script-tests` job runs on `ubuntu-latest` and executes the **Pester** tests in
`tests/scripts/` that cover the release helper scripts (`scripts/compute-version.ps1` and
`scripts/build-repo-json.ps1`). They drive the scripts in a child `pwsh` with a fake `gh` on `PATH`
(no network, no real releases), so they run anywhere `pwsh` is available - locally with:

```bash
pwsh -c "Install-Module Pester -MinimumVersion 5.5.0 -Scope CurrentUser -Force; Invoke-Pester tests/scripts"
```

## Releases & distribution

GoodGlam is distributed through a **self-hosted Dalamud custom repository**: a plugin-master JSON at
`https://forteddyt.github.io/GoodGlam/repo.json` (served from the `gh-pages` branch, alongside the
coverage report). The install flow for users is in **[Installation](Installation)**.

`.github/workflows/release.yml` drives two channels from that one URL:

- **Testing channel - automatic.** Every push to `main` builds Release, stamps the version
  `X.Y.Z.<run_number>` (always just ahead of stable), and refreshes a single rolling **`testing`
  prerelease** whose `latest.zip` + manifest are re-attached each time. It lands in the repo.json
  `TestingAssemblyVersion` field, so only users who enabled **Get plugin testing builds** receive it.
- **Stable channel - manual.** A maintainer runs the workflow from the **Actions** tab
  (**Release** -> **Run workflow**) or via `gh workflow run release.yml -f bump=<patch|minor|major>`.
  The version is **auto-computed** from the latest stable tag and the chosen bump (never hand-typed),
  guarded by strict monotonic + SemVer-format + tag-collision checks, then published as a permanent
  **`vX.Y.Z`** release marked `--latest`. It lands in the repo.json `AssemblyVersion` field, visible
  to everyone.

Both jobs regenerate `repo.json` with `scripts/build-repo-json.ps1` and publish it to `gh-pages`
(with `keep_files: true`, so it coexists with the coverage report). The generator reads the static
fields from the built manifest and each channel's **version from that channel's uploaded manifest
asset**, so the advertised version always matches exactly what ships in that channel's `latest.zip`.

The version stamp flows all the way to the in-game **About** tab (Dalamud exposes it as
`PluginInterface.Manifest.AssemblyVersion`), so the number a user sees is the build they installed.

### How to cut a stable release

1. Open the repo's **Actions** tab -> **Release** workflow -> **Run workflow**.
2. Pick the branch (`main`) and the **bump** (`patch` / `minor` / `major`), then **Run workflow**.
   (Or from a terminal: `gh workflow run release.yml --ref main -f bump=patch`.)
3. Approve the run if the `release` environment has required reviewers configured (see below).

The job computes the next `X.Y.Z`, builds it, tags/publishes `vX.Y.Z` as the latest release, and
updates `repo.json`. Stable users get the update on their next plugin refresh.

### Recommended repo settings

- **`release` environment** (Settings -> Environments): add yourself as a **required reviewer** so a
  stable release pauses for explicit approval. `workflow_dispatch` already requires repo write access;
  this adds a hard gate on top.
- **Tag protection rule** for `v*` (Settings -> Rules/Tags): prevents published `vX.Y.Z` tags from
  being deleted or force-moved, keeping shipped versions immutable.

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
