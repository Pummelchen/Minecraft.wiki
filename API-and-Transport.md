# API And Transport

The server exposes versioned HTTPS endpoints behind nginx and a dedicated Swift-owned WebTransport endpoint for client control traffic.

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

The Swift server HTTPS/API process listens locally:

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

Legacy control channel info:

```text
GET /h3/v1/control
```

WebTransport readiness:

```text
GET /api/v1/transport/webtransport/preflight
```

## Client Write Endpoints

Client write endpoints require authentication.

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

## WebTransport Control Plane

The production near-realtime client/server control plane is WebTransport over HTTP/3/QUIC using the `webtransport-h3` Extended CONNECT protocol. The shared Swift contract tracks draft `draft-ietf-webtrans-http3-15`, the latest active IETF working group draft checked for this project.

The selected deployment is option 2: WebTransport is kept away from nginx. nginx keeps serving the website, operator/status HTTPS APIs, and release downloads. The Swift server app owns the WebTransport control endpoint directly on UDP `443` while nginx owns TCP `443`:

```text
https://pummelchen.91.99.176.243.nip.io:443/webtransport/v1/control
```

Clients discover that endpoint through:

```text
GET /api/v1/transport/webtransport/preflight
```

The preflight endpoint reports whether the Swift-owned session engine is live. A ready endpoint requires:

- `SETTINGS_WT_ENABLED > 0`
- `SETTINGS_ENABLE_CONNECT_PROTOCOL = 1`
- `SETTINGS_H3_DATAGRAM = 1`
- QUIC `max_datagram_frame_size > 0`
- QUIC `reset_stream_at`

The preflight payload must include `uses_nginx = false` and `server_public_key_x963_base64`. The public key pin is derived from the live Let's Encrypt leaf certificate and lets the client verify QUIC/TLS while keeping the WebTransport certificate flight small. Current nginx HTTP/3 support does not expose WebTransport session forwarding primitives to the Swift app.

Supported WebTransport stream actions:

- `fetch_events`
- `current_release`
- `ack_event`
- `register_client`
- `status_report`
- `sync_run_report`
- `heartbeat_report`
- `inventory_upload`
- `diagnostics_upload`
- `defaults_events_upload`

## Transport Direction

- Ordinary website/status data use HTTPS on the nip.io hostname.
- Raw HTTP/IP access redirects to the HTTPS hostname. Local checks can still use `127.0.0.1`.
- Large downloads are served by nginx.
- Near realtime control, current release metadata, client reports, inventory, diagnostics, defaults events, and acknowledgements use the Swift-owned WebTransport endpoint on UDP `443` when preflight is green.
- The production client does not silently fall back to authenticated HTTPS polling. If WebTransport cannot connect, the GUI shows WebTransport as degraded or cannot-connect so the transport problem is visible.

## Payload Rules

- WebTransport control stream JSON payloads are bounded to 512 KiB.
- Individual stored control event payloads are bounded to 16 KiB.
- Client IDs are validated.
- Tokens are required for writes.
- QUIC datagrams are negotiated for WebTransport capability, but production control traffic uses authenticated streams and does not trust or echo datagram payloads.
- Downloads are not accepted through control channels.
- Control event payloads must remain small and safe to display.
- API responses include no-store cache behavior.
- Swift API responses include `X-Content-Type-Options`, `X-Frame-Options`, and `Referrer-Policy` headers.
