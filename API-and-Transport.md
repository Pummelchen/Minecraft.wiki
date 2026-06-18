# API And Transport

The server exposes versioned HTTPS endpoints behind nginx. nginx is the only public web edge for the monitor, release downloads, status APIs, and authenticated client control traffic.

## Public Edge

nginx serves:

```text
/
/downloads/*
/api/v1/*
```

Primary public origin:

```text
https://pummelchen.91.99.176.243.nip.io
```

The Swift server API process listens locally:

```text
127.0.0.1:8787
```

## Status Endpoints

Server status:

```text
GET /api/v1/status
```

Current release:

```text
GET /api/v1/releases/current
```

The current release payload includes `dmg_url` and `dmg_sha256` together when a macOS installer DMG is part of the active release. The client uses those fields to verify and self-update `MCPummelchenModClient.app`; the fields must be omitted together when no DMG is available.

Client health summary:

```text
GET /api/v1/clients/health
```

Control channel metadata:

```text
GET /api/v1/control/info
```

## Client Write Endpoints

Client write endpoints require authentication.

```text
Authorization: Bearer <client-token>
X-Pummelchen-Client-ID: <client-id>
```

```text
POST /api/v1/clients/register
POST /api/v1/clients/heartbeat
POST /api/v1/clients/sync-runs
POST /api/v1/clients/inventory
POST /api/v1/clients/diagnostics
POST /api/v1/clients/defaults-events
```

Control endpoints:

```text
POST /api/v1/control/events
GET  /api/v1/control/events
POST /api/v1/control/acks
```

## Live Update Control

The macOS client uses authenticated HTTPS long polling through nginx for near-realtime live update control. The Swift server owns the control event store in DuckDB; nginx proxies `/api/v1/control/*` to the local Swift process.

Supported control flow:

- Client polls `GET /api/v1/control/events?client_id=<id>&wait_seconds=25`.
- Server returns pending events or waits up to the requested bounded timeout.
- Events such as `release_available`, `sync_required`, `defaults_changed`, and `client_sync_requested` trigger immediate sync.
- Client verifies release metadata and manifest checksums before downloading missing or corrupt files.
- Client reports sync status, inventory, diagnostics, and defaults health through authenticated HTTPS writes.
- Client acknowledges handled events through `POST /api/v1/control/acks`.

Large release downloads still come from nginx static files and are verified by SHA-256. Downloads are not accepted through control APIs.

## Transport Direction

- Ordinary website/status data use HTTPS on the nip.io hostname.
- Raw HTTP/IP access redirects to the HTTPS hostname. Local checks can still use `127.0.0.1`.
- Large downloads are served by nginx.
- Live update control, client reports, inventory, diagnostics, defaults events, and acknowledgements use authenticated HTTPS through nginx.
- The GUI shows two player-facing endpoint statuses: `Mod Download Server` and `Live Update Server`.

## Payload Rules

- Request bodies are size bounded.
- Individual stored control event payloads are bounded to 16 KiB.
- Client IDs are validated.
- Tokens are required for writes.
- Downloads are not accepted through control channels.
- Control event payloads must remain small and safe to display.
- API responses include no-store cache behavior where live data is served.
- Swift API responses include `X-Content-Type-Options`, `X-Frame-Options`, and `Referrer-Policy` headers.
