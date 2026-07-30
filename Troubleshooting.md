# Troubleshooting

A checklist for when GoodGlam isn't behaving as expected. For how things are *supposed* to work, see
[Usage](Usage) and [Configuration](Configuration); for the Eorzea Collection networking specifics,
see [Data transport](Data-Transport).

## The plugin doesn't seem loaded

- Confirm the dev plugin path points at the built `GoodGlam.dll`
  (`/xlsettings` -> **Experimental** -> **Dev Plugin Locations**) and that **GoodGlam** is enabled in
  the installer. See [Installation](Installation).
- Open the Dalamud log (`/xllog`) and look for `GoodGlam loaded.`. If it's missing, the plugin
  didn't initialize - check the log for an exception.
- Make sure the DLL was built against a compatible Dalamud API level (see [Development](Development)).

## No drops are being recorded

- Is **Enable drop notifications** on? When off, GoodGlam checks nothing. See
  [Configuration](Configuration).
- Drops are only scanned from the **Need/Greed/Pass** roll window. Use `/goodglam dump` while that window
  is open to confirm GoodGlam can see the items.
- Use `/goodglam check <itemId>` with a known game item ID to run the full popularity check on demand
  and watch the result in `/xllog`.
- Only **gear** items are resolved; non-gear rollables are skipped.

## Items I expected to be "popular" aren't flagged

- Your **loves threshold** may be too high - lower it in [Configuration](Configuration).
- Your **filters** may be excluding the matching glamours. Try **Reset filters** and re-check; a
  filter change is a fresh lookup, not a reused cached result.
- Results are **cached** per item + filter set for the **cache lifetime** (default 12h). If a glamour
  recently crossed your threshold, you may be seeing a cached miss - lower the cache lifetime or wait
  for it to expire.
- A lookup that **couldn't reach Eorzea Collection** is no longer cached, so a temporary block or
  network blip won't keep an item marked unpopular until the cache expires - the next drop of that
  item retries. If lookups are failing rather than merely returning nothing, the log says so; see
  [Nothing reaches Eorzea Collection](#nothing-reaches-eorzea-collection).

## Verify the glow/notification path

- Run `/goodglam glow` to force the logo glow on without an Eorzea Collection lookup. If the logo
  glows and clears when you open the GoodGlam window, the notification path works and the issue is upstream
  (detection or the EC lookup).
- If the floating logo isn't visible at all, enable **Show floating logo button** in
  [Configuration](Configuration).

## Nothing reaches Eorzea Collection

- GoodGlam uses a single **in-process HTTP client** on every platform (native Windows, Wine and
  Linux alike). There is no `curl.exe` subprocess any more, so nothing here depends on an external
  binary or on AV/EDR allowing one.
- **A `403` is usually not your fault.** Cloudflare challenges some egress IPs; the log says
  `Cloudflare challenge for this IP`. It's tied to the address, not to your setup, so it typically
  clears by itself - a VPN toggle or a different connection can change the outcome.
- If the log instead mentions the request **falling back to HTTP/1.1**, that's the other refusal:
  EC only answers HTTP/2. Something in the path (a proxy or TLS-inspecting security product) is
  preventing HTTP/2 from being negotiated.
- Full background is in **[Data transport](Data-Transport)**.

## Found a bug?

The quickest way to report one is the **Report Bug** button in the plugin UI (on the **About**
tab). It opens GitHub's new-issue
page with the **bug-report form pre-selected**, which asks for the details we need to triage —
including your **operating system**, which is especially useful since Eorzea Collection is reached
differently on Windows than under Wine/Linux (see **[Data transport](Data-Transport)**).

## Still stuck?

Capture the relevant `/xllog` output and open an issue on the
[GoodGlam repository](https://github.com/forteddyt/GoodGlam/issues) — the in-plugin **Report Bug**
button above is the easiest path.
