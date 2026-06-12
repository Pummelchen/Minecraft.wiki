# Server App

The server app is a Swift service for Debian 13 x86-64.

Current package path:

```text
Server App/PummelchenServer
```

The service binary is:

```text
pummelchen-server
```

## Runtime Role

The server app is responsible for:

- API status endpoints.
- Current release metadata.
- Client registration and heartbeat intake.
- Client inventory and diagnostics intake.
- Control event creation, polling, and acknowledgement.
- Release validation.
- Safe Minecraft server operation jobs.
- DuckDB writes for server-owned state.

## Default Live Binding

```text
127.0.0.1:8787
```

nginx exposes the public routes and proxies application endpoints to this local binding.

## Useful Commands

Smoke check:

```text
pummelchen-server smoke --project-root /opt/pummelchen-swift/runtime
```

Run API server:

```text
pummelchen-server serve \
  --project-root /opt/pummelchen-swift/runtime \
  --host 127.0.0.1 \
  --port 8787
```

## Systemd Service Shape

Recommended service name:

```text
pummelchen-swift-server.service
```

Recommended service constraints:

- Bind only to localhost.
- Restart on failure.
- Use a dedicated runtime directory.
- Allow writes only to the runtime state directory.
- Keep nginx as the public edge.

## Runtime Directory

Recommended live root:

```text
/opt/pummelchen-swift/runtime
```

Expected important subpaths:

```text
data/pummelchen.duckdb
site/public
site/public/downloads/current-release.json
site/public/downloads/releases/<release-id>/client-sync-manifest.tsv
```

## Health Checks

Local API:

```text
curl http://127.0.0.1:8787/api/v1/status
```

Through nginx:

```text
curl http://127.0.0.1/api/v1/status
```

Public:

```text
curl https://pummelchen.91.99.176.243.nip.io/api/v1/status
```

Compatibility:

```text
curl http://91.99.176.243/api/v1/status
curl http://91.99.176.243:7788/api/v1/status
```

These HTTP compatibility URLs should return redirects to the HTTPS hostname, not direct application content.

## Live Service Notes

- The Swift service binary is installed at `/opt/pummelchen-swift/bin/pummelchen-server`.
- The systemd service is `pummelchen-swift-server.service`.
- The service starts the Minecraft NeoForge runtime when `PUMMELCHEN_MINECRAFT_AUTOSTART=true`.
- RCON is intended to stay reachable only locally.
- The public website and API are exposed by nginx, not directly by the Swift process.
