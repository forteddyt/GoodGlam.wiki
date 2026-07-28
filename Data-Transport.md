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

> **A transport only counts as succeeding when the response says so.** curl exits `0` for any
> transfer it *completed*, and a Cloudflare challenge is - as far as curl is concerned - a perfectly
> successful download of a block page. Exit code alone therefore cannot tell a usable body from a
> refusal, so the curl transport asks curl to append the response status (`--write-out`), splits it
> back off, and reports anything outside `2xx` as no answer. Without that check a block page is
> handed to the scraper, which finds no glamours in it and reports the item as having **zero
> loves** - and, because "success" also flips the preferred transport, the composite would wrongly
> pin itself to curl.

> **Don't force `--http2` on the curl path.** EC's edge does refuse HTTP/1.1, but curl already
> negotiates HTTP/2 over TLS via ALPN whenever its libcurl was built with it, so the flag adds
> nothing where it works. Where it *doesn't* work it is fatal: curl rejects an unsupported protocol
> option while parsing arguments, exiting `2` without issuing a request. That silently disabled the
> curl path entirely on Windows. Dropping the flag restores the request - though see below for
> whether EC then answers it. `CurlTransportTests` runs against the stock Windows binary on CI to
> keep the argument list honest.

## Status: the curl fallback no longer reaches EC on stock Windows

Two independently verified facts now collide:

- `C:\Windows\System32\curl.exe` is built **without HTTP/2** (on windows-latest:
  `libcurl/8.16.0 Schannel zlib/1.3.1 WinIDN` - no nghttp2). A libcurl without HTTP/2 advertises
  only `http/1.1` in ALPN, so *every* request it makes is HTTP/1.1.
- EC's edge **refuses HTTP/1.1 outright** - negotiated HTTP/2 returns `200`, forced HTTP/1.1
  returns `403`, regardless of User-Agent.

So on a stock Windows install the subprocess fallback receives a `403` and can never produce a
body. It now reports that honestly (as a blocked response) rather than aborting silently, but it is
not a working route.

This also undermines the original premise above. The block was attributed to Cloudflare
fingerprinting **.NET's TLS ClientHello**, but the same curl binary gets `403` on HTTP/1.1 and `200`
on HTTP/2 - so what EC actually refuses is the **HTTP version**, not the TLS stack. That is
consistent with the in-process transport being fixed simply by pinning HTTP/2, and with .NET
reaching EC successfully from a native-Windows runner once it does. If managed HTTP/2 works on
Windows, the subprocess has no remaining job.

## Reaching EC vs. finding nothing

These two outcomes look alike but must never be confused:

- **EC answered, and there is nothing to report** - the item isn't catalogued, or it has no
  glamours. An ordinary negative result: `null` / an empty popularity.
- **EC never answered** - blocked, empty, or an unparseable (non-JSON) reply. This raises
  `EcUnavailableException`.

The distinction is what keeps a temporary block from becoming a lasting wrong answer. Results are
cached (below), so when both cases collapsed into "empty" a single Cloudflare block was stored as a
genuine *zero loves* verdict and repeated for the whole cache TTL - up to 12 hours - even after EC
became reachable again. Failing loudly instead means the lookup is simply not cached, and the next
drop of that item asks EC again.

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
- There's per-lookup process-spawn overhead.
- It gets **no coverage from the live integration suite**, because it only activates once managed
  HTTP is blocked - which never happens on CI, where the runner's in-process client reaches EC
  fine. `CurlTransportTests` therefore drives the real curl binary against a throwaway loopback
  listener, which is the only automated coverage this path has.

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
