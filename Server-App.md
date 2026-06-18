# Server App

The server app is a Swift service for Debian 13 x86-64.

Current package path:

```text
Server App/MCPummelchenModServer
```

The service binary is:

```text
MCPummelchenModServer
```

## Runtime Role

The server app is responsible for:

- API status endpoints.
- Current release metadata.
- Client registration and heartbeat intake.
- Client inventory and diagnostics intake.
- Authenticated client control events through nginx-proxied HTTPS APIs.
- Control event creation, polling, and acknowledgement.
- Release validation.
- Safe Minecraft server operation jobs.
- Multi-version Minecraft server staging while the oldest supported version remains live.
- DuckDB writes for server-owned state.

## Supported Minecraft Versions

The live server remains `/opt/pummelchen-swift/runtime/minecraft` and currently serves the oldest supported play version. New Minecraft versions are installed into clear staging folders such as `/opt/pummelchen-swift/runtime/minecraft-26.2`, configured on separate ports, and validated before they become candidates for live play.

Client releases should include all supported NeoForge client profiles and Multiplayer entries so players can see each supported server as `Pummelchen Server <version>`.

DuckDB stores the supported version list in `core.minecraft_server_versions`. Mod sources, update scans, scan results, release rows, client reports, and client inventory rows carry Minecraft/NeoForge version fields so staged versions can be prepared without polluting the live version data.

The Swift API exposes the supported version list at `/api/v1/minecraft/server-versions`. nginx proxies that endpoint to the server app, and the public monitor refreshes it every 5 seconds to render the switchable Minecraft version cards and links to version-specific pages such as `server-26.1.2.html` and `server-26.2.html`.

## Default Live Binding

```text
127.0.0.1:8787
```

nginx exposes the public routes and proxies application endpoints to this local binding.

nginx exposes the public routes and proxies application endpoints to this local binding, including `/api/v1/control/*` for client live updates.

## Useful Commands

Smoke check:

```text
MCPummelchenModServer smoke --project-root /opt/pummelchen-swift/runtime
```

Seed and scan mod source URLs:

```text
MCPummelchenModServer mod-update-scan \
  --project-root /opt/pummelchen-swift/runtime \
  --duckdb /opt/pummelchen-swift/runtime/data/pummelchen.duckdb \
  --minecraft-version 26.1.2 \
  --loader neoforge \
  --loader-version 26.1.2.76 \
  --seed-from-tested-updates true \
  --max-urls-per-window 5 \
  --window-seconds 10
```

The scanner stores mod source URLs in DuckDB, supports multiple URLs per mod, and records each result before any update is considered for validation. With seeding enabled it covers Tested Updates, the website server/client mod inventories, active release manifests, and rejected failed-mod rows, so the website can display real scan status for server mods, client mods, shaders, resource packs, configuration files, and failed candidates.

Run API server:

```text
MCPummelchenModServer serve \
  --project-root /opt/pummelchen-swift/runtime \
  --host 127.0.0.1 \
  --port 8787
```

## Systemd Service Shape

Recommended service name:

```text
MCPummelchenModServer.service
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

Canonical public endpoint:

```text
curl https://pummelchen.91.99.176.243.nip.io/api/v1/status
```

Raw HTTP/IP access should redirect to the HTTPS hostname, not serve direct application content.

## Live Service Notes

- The Swift service binary is installed at `/opt/pummelchen-swift/bin/MCPummelchenModServer`.
- The systemd service is `MCPummelchenModServer.service`.
- The service starts the Minecraft NeoForge runtime when `PUMMELCHEN_MINECRAFT_AUTOSTART=true`.
- RCON is intended to stay reachable only locally.
- The public website and API are exposed by nginx, not directly by the Swift process.
