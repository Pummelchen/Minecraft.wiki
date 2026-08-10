# API and Transport

Caddy is the only public web edge. It serves static website and release files directly and proxies versioned API requests to loopback-only Swift services.

| Public prefix | Swift upstream |
|---|---|
| `/api/` and `/api/26.1.2/` | `127.0.0.1:8787` |
| `/api/26.2/` | `127.0.0.1:8788` |
| `/api/26.3/` | `127.0.0.1:8789` |

The route contract is tracked in `Server App/caddy/PummelchenRoutes.caddy`. The Swift router is implemented in `MCPummelchenModServerCore.swift`.

## Read endpoints

The current server exposes these unversioned application routes behind each public version prefix:

- `GET /api/v1/status`
- `GET /api/v1/releases/current`
- `GET /api/v1/clients/health`
- `GET /api/v1/minecraft/server-versions`
- `GET /api/v1/site/live-stats`
- `GET /api/v1/site/mod-inventory/mods`
- `GET /api/v1/site/mod-inventory/server`
- `GET /api/v1/site/mod-inventory/client`
- `GET /api/v1/site/failed-mods`
- `GET /api/v1/site/release-history`
- `GET /api/v1/site/update-activity`
- `GET /api/v1/site/neoforge-version`
- `GET /api/v1/site/release-health`
- `GET /api/v1/control/info`
- `GET /api/v1/releases/<release-id>/client-sync-manifest.tsv`

## Write and control endpoints

- `POST /api/v1/minecraft/server-control`
- `POST /api/v1/control/events`
- `GET /api/v1/control/events`
- `POST /api/v1/control/acks`
- `POST /api/v1/clients/register`
- `POST /api/v1/clients/heartbeat`
- `POST /api/v1/clients/sync-runs`
- `POST /api/v1/clients/inventory`
- `POST /api/v1/clients/diagnostics`
- `POST /api/v1/clients/defaults-events`

Client report handlers require `Authorization: Bearer <token>` and validate the client ID. The current control-event create, poll, and acknowledgement handlers do not call the same authorization guard, despite the client identity contract describing authenticated control traffic. Treat this as an unresolved security decision; do not silently change either side without reviewing all clients and deployment policy.

`POST /api/v1/minecraft/server-control` uses a separate password from `PUMMELCHEN_SERVER_CONTROL_PASSWORD`. The handler accepts only `start` and `stop` for the configured version-specific systemd unit and compares the submitted password without early exit. Do not expose this credential in logs, documentation, or client-visible configuration.

## Release downloads

Large files are served by Caddy from the public downloads tree, never through the control API. Mutable current-release pointers are not cached. Immutable release-directory artifacts receive long-lived immutable caching, while mutable top-level aliases use a short cache.

Clients must validate release identifiers, manifest paths, file sizes, and SHA-256 values before installing downloaded content.

## Control flow

1. A client reads control metadata from `/api/v1/control/info`.
2. The client polls `/api/v1/control/events` with its client ID and last event position.
3. Sync-triggering event types cause the client to fetch current-release metadata and its manifest.
4. The client verifies and installs only missing or invalid files.
5. The client reports sync and inventory state and acknowledges the event.

Control payloads are bounded and must not contain download URLs or file references. Downloadable content belongs in release metadata and manifests.

## HTTP behavior

- The canonical public protocol is HTTPS.
- HTTP and the legacy port `7788` redirect to the canonical HTTPS host.
- Swift APIs add defensive response headers and use `no-store` for live data.
- Caddy owns TLS, HTTP/2, HTTP/3, compression, cache policy, and access logging.
