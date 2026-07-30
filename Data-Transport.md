# Data transport

Eorzea Collection (EC) has **no public API**, so GoodGlam scrapes two endpoints over plain HTTP.
It reaches them through a transport seam (`IEcTransport`) with a single implementation: an
in-process `HttpClient`, on every platform.

That seam once had a second implementation - a `curl.exe` subprocess for native Windows. This page
explains why that existed, why it turned out to be unnecessary, and the one rule that actually
matters now.

## The rule that matters: EC refuses HTTP/1.1

EC's Cloudflare edge answers **HTTP/2** and returns **403** to **HTTP/1.1**. That's the whole story,
so every request pins HTTP/2 (`EcRequest.PinHttp2`).

.NET's `HttpClient` defaults to HTTP/1.1, which is why managed HTTP appeared to be "blocked".

## What the block was mistakenly attributed to

The original design read the 403 as Cloudflare **fingerprinting .NET's TLS ClientHello** (JA3/JA4)
on native Windows, and worked around it by shelling out to the system `curl.exe`, whose Schannel
handshake Cloudflare accepted. Under Wine the situation looked inverted - no `curl.exe` in the
prefix, but in-process HTTP worked - so the transport tried managed first and fell back to curl.

That diagnosis was wrong, and one experiment separates the two explanations. Take a **single curl
binary** (one TLS stack, one fingerprint) and vary only the HTTP version:

| request | result |
|:---|:---|
| negotiated HTTP/2 (ALPN) | **200** |
| `--http1.1` | **403** |
| `--http1.1`, curl's default UA | 403 |
| `--http1.1`, Firefox UA | 403 |

Same handshake either way, so the discriminator is the **HTTP version**, not the TLS fingerprint
and not the User-Agent. Wine appeared to "work" only because of unrelated defaults, not a friendlier
fingerprint.

## Why the subprocess is gone

Once requests pin HTTP/2, the in-process client works everywhere - including native Windows, which
CI verifies on every run (see below). That alone leaves the subprocess with no job. Two further
findings settled it:

- **Windows' bundled `curl.exe` cannot reach EC at all.** `C:\Windows\System32\curl.exe` is built
  without HTTP/2 (`libcurl/8.16.0 Schannel zlib WinIDN` - no nghttp2), so it can only offer
  `http/1.1` in ALPN, which EC refuses. The fallback could never have worked on a stock install.
- **It had also been silently inert.** When the HTTP/2 pin was introduced, `--http2` was added to the
  curl arguments too. curl rejects an unsupported protocol option *while parsing arguments*, exiting
  `2` without issuing a request - so on native Windows the fallback made no requests at all.

Removing it also retires the subprocess costs: no process-spawn per lookup, and nothing that looks
unusual to AV/EDR when spawned from the game.

## How we keep Windows working

The plugin ships on Windows, so "managed HTTP works on native Windows" shouldn't rest on assumption.
It was established directly: a diagnostic probe run from a `windows-latest` runner reported
`negotiated : HTTP/2.0` against live EC, using the plugin's own request builder and with no fallback
transport present.

That evidence is a point-in-time check rather than a standing guard. CI no longer contacts EC at all
(see the wiki **Development** page for why), so nothing continuously re-verifies reachability from
Windows - a deliberate trade, since the live check was gated on Cloudflare's willingness to serve a
CI runner and so failed for reasons unrelated to the code. What CI does still guarantee on Windows
is that the request is built correctly: `ManagedHttpTransportTests` pins the HTTP/2 version, the
version policy, and the headers, which is the part a regression would actually break.

If EC refuses a request, the log names the cause rather than reporting a bare status: a
`cf-mitigated` challenge, or a request that ended up on HTTP/1.1 (see `ManagedHttpTransport`). With
no second transport to fall back to, that message is the whole diagnosis, so both branches are
covered by tests.

## The two EC requests

Both go through the transport seam; the Eorzea Collection client builds and parses them:

1. **Bridge** - `POST /gear/<slot>/search` maps a game item ID to EC's own item ID (match on the
   `XIVApiId` field; see the [three item-ID spaces](Architecture#the-three-item-id-spaces)).
2. **Popularity** - `GET /glamours?...&filter[orderBy]=loves` plus the active `filter[...]` params,
   then parse the top glamour's love count and name.

Results are cached per game item ID **+ filter signature** to stay polite to EC (see
[Configuration](Configuration)).

## Reaching EC vs. finding nothing

These two outcomes look alike but must never be confused:

- **EC answered, and there is nothing to report** - the item isn't catalogued, or it has no
  glamours. An ordinary negative result: `null` / an empty popularity.
- **EC never answered** - blocked, empty, or an unparseable (non-JSON) reply. This raises
  `EcUnavailableException`.

The distinction is what keeps a temporary block from becoming a lasting wrong answer. Results are
cached, so when both cases collapsed into "empty" a single Cloudflare block was stored as a genuine
*zero loves* verdict and repeated for the whole cache TTL - up to 12 hours - even after EC became
reachable again. Failing loudly instead means the lookup is simply not cached, and the next drop of
that item asks EC again.

## A cleaner direction (not a commitment)

Because in-process .NET `HttpClient` can reach GitHub static hosting
(`raw.githubusercontent.com`, `*.github.io`) without ever being challenged, a viable alternative is
to move the scraping **off the client**:

- a scheduled job (e.g. GitHub Actions) crawls EC and builds a compact static
  JSON index (`xivApiId -> { loves, glamId }`),
- the plugin then just **downloads that static file in-process** and does in-memory lookups - no
  in-game scraping, and no exposure to per-IP Cloudflare challenges.

Thanks to the `IGlamSource` seam (see [Architecture](Architecture#key-seams)), such a static-index
client could replace the live Eorzea Collection client without touching the loot/resolver/notify
code. This is described here as a technical option only; product direction is tracked in the
project's issues, not in the codebase.
