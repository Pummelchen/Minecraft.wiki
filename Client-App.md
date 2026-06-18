# Client App

The client app is a Swift macOS app for Apple Silicon players.

Current package path:

```text
Client App/MCPummelchenModClient
```

## Target Platform

- macOS 26.
- Apple Silicon M1-M5.
- Private player group distribution.

## Responsibilities

- Display current sync status.
- Show server release information.
- Run manual sync on demand.
- Run background sync through a helper.
- Validate downloaded files by checksum.
- Keep installed mod/resource/shader/config inventory in local DuckDB.
- Show release history and diagnostics.
- Receive server control messages over WebTransport.
- Repair missing or mismatched files through the app UI.
- Self-update the macOS app from the server DMG and relaunch after a verified replacement.
- Retry transient network failures without requiring player action.

## Local State

Recommended state root:

```text
~/Library/Application Support/Pummelchen
```

Recommended local database:

```text
~/Library/Application Support/Pummelchen/client.duckdb
```

The DMG embeds `libduckdb.dylib` inside the app bundle and the Swift client calls DuckDB in-process through the C API. Players do not need Homebrew or a separate DuckDB install for local sync history, endpoint status, defaults health, manifest audit, or inventory tracking.

The DMG build stamps the app bundle with `PummelchenReleaseID`. During sync, the app compares that bundle release marker with the server `release_id`. When the server advertises `dmg_url` and `dmg_sha256` in `current-release.json` and the installed app is older, the client downloads the DMG, verifies SHA256, mounts it read-only, validates the replacement app bundle, stages it, exits, replaces `MCPummelchenModClient.app`, and opens the updated app automatically.

Recommended Minecraft target:

```text
~/Library/Application Support/minecraft
```

## Server URL

The client should prefer the HTTPS origin:

```text
https://pummelchen.91.99.176.243.nip.io
```

Raw IP HTTP endpoints remain available for compatibility and diagnostics, but the normal player-facing path should use HTTPS.

## WebTransport Control

The client discovers the dedicated WebTransport endpoint through:

```text
GET /api/v1/transport/webtransport/preflight
```

When preflight reports `ready = true`, the client opens:

```text
https://pummelchen.91.99.176.243.nip.io:443/webtransport/v1/control
```

The WebTransport channel carries current release metadata, control events, acknowledgements, sync run reports, inventory uploads, defaults reports, diagnostics, and status/heartbeat messages. Large release downloads still come from nginx and are verified by SHA-256.

## Expected GUI

The GUI should make these states obvious:

- Synced.
- Sync available.
- Sync running.
- Checksum mismatch.
- Repair required.
- Server unreachable.
- Client config defaults repaired.

## Client Defaults

The client app should manage project defaults such as:

- Memory allocation.
- Active shader selection.
- Resource pack order.
- Required client config values.
- Versioned server entries in the Minecraft server list.
- Versioned NeoForge launcher profiles for every supported server version.

Supported servers are named with their Minecraft version, for example `Pummelchen Server 26.1.2` and `Pummelchen Server 26.2`. The oldest supported server remains the live play target until newer versions pass the validation chain.

The local client DuckDB stores supported server versions in `client_supported_versions` and records sync runs, manifest audits, defaults health, and installed file inventory with Minecraft/NeoForge version fields. This lets one installed client app keep 26.1.2 live play and 26.2 staging profiles side by side.

## Managed Runtime

The client app manages its own Java and NeoForge runtime requirements.

- Java is installed under `~/Library/Application Support/Pummelchen/java`.
- The current Apple Silicon runtime is Eclipse Temurin Java 25.0.3.
- Corrupt or missing managed Java installs are removed and repaired during sync.
- The Minecraft launcher profile is pointed at the managed Java executable.
- Supported NeoForge client installers are downloaded or bundled and re-run when any required loader version is missing.

## Sync Safety

- Never partially overwrite a verified working file.
- Download into temporary files first.
- Validate checksum before promotion.
- Quarantine unmanaged files when they conflict with the managed release.
- Record every sync run, manifest audit, endpoint health sample, defaults-health row, and verified inventory row in local DuckDB.
- Report status and inventory only through authenticated WebTransport.
- Treat client-app replacement as a verified release artifact operation: no relaunch is allowed until the DMG checksum, bundle release marker, signature, helper binary, and embedded DuckDB dylib validate.

## Repair Behavior

The client treats the server release manifest as authoritative.

- Release metadata, manifests, downloads, and client reports use retry/backoff for transient network failures.
- The status view audits the installed release against the manifest when the local release marker matches the server release.
- Missing, empty, size-mismatched, or SHA256-mismatched managed files put the app into `Repair Needed`.
- `Sync Now` downloads only the failed files, verifies size and SHA256, and then atomically replaces the local copy.
- Failed sync runs are recorded locally and reported to the server when the client API token is configured.
- Server-side client health uses the uploaded sync run, inventory, and defaults-health events to show operators which clients are synced, blocked, corrupt, or need defaults repair.
