# Website

> **Design stage.** Nothing here is implemented.

Served by Caddy over HTTPS. Static pages plus a small read-only API on loopback.

## What it shows

A version selector across the top — 26.1, 26.2, 26.3 — and for the selected version:

- **The mod list**: name, category, and a link to the original mod page.
- **Server state**: running, sleeping, starting or stopped.
- **Latency**: the visitor's measured round-trip time to the host.

The visual treatment carries over the glass design from the previous site. The stylesheet survives at `Server App/caddy/site/public/assets/site-theme.css` on the `archive/v1` tag, along with the hero imagery, so it can be lifted rather than rebuilt.

## Mod lists come from the deployed set

The list is rendered from the **deployed modset**, not from the sheet. The sheet says what someone wants; the modset says what is actually loaded. A visitor asking "what's on this server" deserves the second answer.

Categories come from the provider's own taxonomy — Modrinth and CurseForge both expose them — with the sheet's `Category` column winning when set.

## Server state

| State | Shown as |
|---|---|
| `running` | Player count and uptime |
| `sleeping` | "Connect to start — about 90 seconds" |
| `starting` | Progress hint |
| `stopped` | Administratively down |

The proxy already knows all of this — it holds the ports and sits in the traffic path — so it feeds the API directly rather than the site polling each server.

## Latency, measured honestly

**A browser cannot ping a Minecraft port.** It has no ICMP and no raw sockets. Any page claiming to display true Minecraft latency is measuring something else and labelling it wrongly.

What *is* genuinely measurable is round-trip time to the same host over HTTPS. Since the web server and the Minecraft server are the same machine, it is the same network path and a good proxy — typically within a millisecond or two.

**Mechanism:**

- `GET /api/ping` returns `204 No Content`, `Cache-Control: no-store`, and a `Server-Timing` header carrying the server's own processing time.
- The page takes about seven samples with `performance.now()`.
- The first sample is discarded — it pays for TCP and TLS setup.
- The server-reported processing time is subtracted from each remaining sample.
- The **median** is displayed, not the mean; a single scheduling hiccup should not move the number.

**Label it "your latency to the server host"**, not "ping to the Minecraft server". The measurement is good; the claim should match what was measured.

## API surface

Read-only, no authentication, no client writes. Everything it exposes is already public information.

| Endpoint | Returns |
|---|---|
| `GET /api/versions` | The three Minecraft versions with state, player count, uptime |
| `GET /api/versions/{v}/mods` | Deployed mod list with name, category, source URL |
| `GET /api/ping` | `204`, with `Server-Timing` |

v1 had an authentication asymmetry — client endpoints required a bearer token while control endpoints did not — which contradicted its own written contract. Keeping this API strictly read-only and unauthenticated avoids reintroducing that class of problem: there is no privileged operation to accidentally leave unguarded.

Any future operator actions belong on a separate, authenticated surface, not bolted onto this one.
