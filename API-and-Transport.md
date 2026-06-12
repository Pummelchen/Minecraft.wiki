# API And Transport

The server exposes versioned HTTP endpoints behind nginx.

## Public Edge

nginx serves:

```text
/
/downloads/*
/api/v1/*
/h3/v1/control
```

The Swift server listens locally:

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

Client health summary:

```text
GET /api/v1/clients/health
```

Control channel info:

```text
GET /h3/v1/control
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

## Transport Direction

- Ordinary status and release metadata can use HTTPS.
- Large downloads are served by nginx.
- Near realtime control should use HTTP/3 over QUIC where available.
- HTTP polling remains the fallback for networks where UDP/QUIC is blocked.

## Payload Rules

- JSON payloads are bounded.
- Client IDs are validated.
- Tokens are required for writes.
- Downloads are not accepted through control channels.
- Control event payloads must remain small and safe to display.
