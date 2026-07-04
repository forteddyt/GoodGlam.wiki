# Contributing

Thanks for your interest in improving GoodGlam! This page covers the conventions and the flow for
getting a change merged. For build/test mechanics see [Development](Development); for how the code
fits together see [Architecture](Architecture).

## Before you start

- GoodGlam can be run as a **local build** loaded manually via Dalamud's Dev Plugin Locations (it
  isn't published to the official Dalamud repository). The current Windows transport shells out to
  `curl.exe`, so keep networking changes in mind here - see [Data transport](Data-Transport).
- Product-direction / roadmap decisions are tracked in the repository's **Issues** (and Projects),
  **not** in the codebase. Please don't add status/handoff or roadmap docs to the repo. The fastest
  way to float a feature idea is the **Suggest Feature** button on the plugin's **About** tab — it
  opens a new issue with the feature-request form pre-selected (there's a **Report Bug** button
  beside it for bugs).

## Conventions

- **Language/runtime:** C# on **.NET 10** (`net10.0-windows`, x64).
- **Project style:** nullable reference types are **enabled**, as are implicit usings. Prefer the
  modern collection-expression / `latest` C# features already used in the codebase.
- **ImGui:** use the **`Dalamud.Bindings.ImGui`** bindings (the newer package) - **not** `ImGuiNET`.
- **Dalamud services:** go through the `Services` locator; don't grab Dalamud singletons ad hoc.
- **Keep the seams intact:** new data sources should implement `IGlamSource`; new transports should
  implement `IEcTransport`. The loot/resolver/notify layers depend on interfaces, not concretes.
- **Match the surrounding code.** There is no `.editorconfig`; follow the existing formatting and
  naming you see in nearby files.

## Testing expectations

- Tests use **xUnit** with **FluentAssertions** and **FakeItEasy**, in `tests/GoodGlam.Tests`
  (mirroring the `src` layout). Internals are visible to the test project via `InternalsVisibleTo`.
- **Add or update tests** for the behavior you change, especially in the EC/transport, filter,
  history, and logo-glow areas (these already have good coverage to model after).
- Run the full suite before opening a PR:

  ```bash
  dotnet test GoodGlam.slnx -c Release --settings coverlet.runsettings
  ```

- CI runs build + test + coverage on every PR (see [Development](Development#ci--coverage)). Coverage
  is reported as a sticky PR comment; try not to regress it.

## Pull request flow

1. Fork/branch and make your change.
2. Keep the diff focused; unrelated cleanups belong in their own PR.
3. Ensure `dotnet build` and `dotnet test` are green locally.
4. Open a PR against `main` with a clear description of the behavior change and any in-game
   verification you did (the `NeedGreed` hook path can't be exercised by unit tests).
5. Address review feedback; CI must be green to merge.

## Documentation changes

- The **[README](https://github.com/forteddyt/GoodGlam)** is the entry point; deeper docs live in
  this wiki.
- The wiki is a **submodule** of the main repo (`forteddyt/GoodGlam.wiki`). To work on it locally:

  ```bash
  git submodule update --init wiki
  ```

  Edit pages under `wiki/`, commit in that submodule, push to the wiki remote, then bump the
  submodule pointer in the main repo.
