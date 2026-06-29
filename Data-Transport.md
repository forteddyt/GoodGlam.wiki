# Data transport

Eorzea Collection (EC) has **no public API**, and the way GoodGlam talks to it differs by platform.
This page explains why - it's the single biggest "gotcha" in the project. GoodGlam hides the
difference behind a transport seam (`IEcTransport`).

## The problem: Cloudflare TLS fingerprinting

On **native Windows**, EC's Cloudflare WAF **hard-blocks .NET's managed HTTP stacks**. Both
`SocketsHttpHandler` and `WinHttpHandler` get a `403` - even with full browser-like headers -
because Cloudflare fingerprints the **TLS ClientHello** (JA3/JA4), not the headers. You cannot
header-spoof your way past it.

The system **`curl.exe`** (libcurl/Schannel, shipped with Windows 10 1803+) produces a TLS handshake
Cloudflare **accepts**, so on Windows GoodGlam shells out to it via `System.Diagnostics.Process`.
Dalamud does not sandbox plugins, so `Process.Start` is allowed.

## The twist: Linux/Wine is the opposite

Under **XIVLauncher.Core (Wine) on Linux** the situation inverts:

- there is **no `curl.exe`** in the Wine prefix (launching a native `curl` via `Process.Start`
  fails), but
- the in-process .NET `HttpClient` **reaches EC fine** - Wine's TLS goes through GnuTLS/OpenSSL, a
  fingerprint Cloudflare accepts (`HTTP 200`, verified against the live site).

So neither approach works everywhere: Windows needs `curl.exe`, Linux needs in-process HTTP.

## The solution: try managed first, fall back to curl

Rather than sniff the OS, the transport seam is a **composite** that wraps two strategies:

1. Try the **managed transport** (in-process `HttpClient`) first - works under Wine and most
   platforms.
2. If it comes back blocked (Cloudflare `403`), fall back to the **curl transport** (`curl.exe`).
3. Whichever last succeeded becomes the primary path, so steady-state traffic uses one working
   transport instead of probing every time.

This is **self-correcting**: `curl.exe` is spawned only on native Windows where managed HTTP is
blocked, and is dropped automatically if Cloudflare ever stops fingerprinting .NET's stack - no Wine
detection required.

## The two EC requests

Both go through the transport seam; the Eorzea Collection client builds and parses them:

1. **Bridge** - `POST /gear/<slot>/search` maps a game item ID to EC's own item ID (match on the
   `XIVApiId` field; see the [three item-ID spaces](Architecture#the-three-item-id-spaces)).
2. **Popularity** - `GET /glamours?...&filter[orderBy]=loves` plus the active `filter[...]` params,
   then parse the top glamour's love count and name.

Results are cached per game item ID **+ filter signature** to stay polite to EC (see
[Configuration](Configuration)).

## Known trade-offs of the curl path (Windows)

- A child process spawned from the game can look unusual to **AV/EDR**.
- This design would be **rejected by the official Dalamud plugin repository**, which is why GoodGlam
  ships as a dev plugin.
- There's per-lookup process-spawn overhead.

## A cleaner direction (not a commitment)

Because in-process .NET `HttpClient` **can** reach GitHub static hosting
(`raw.githubusercontent.com`, `*.github.io`) even on Windows - only EC itself is blocked there - a
viable alternative is to move the scraping **off the client**:

- a scheduled job (e.g. GitHub Actions, where `curl` runs fine) crawls EC and builds a compact static
  JSON index (`xivApiId -> { loves, glamId }`),
- the plugin then just **downloads that static file in-process** and does in-memory lookups - no
  subprocess, no in-game scraping.

Thanks to the `IGlamSource` seam (see [Architecture](Architecture#key-seams)), such a static-index
client could replace the live Eorzea Collection client without touching the loot/resolver/notify
code. This is described here as a technical option only; product direction is tracked in the
project's issues, not in the codebase.
