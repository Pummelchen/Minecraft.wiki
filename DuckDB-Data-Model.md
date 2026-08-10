# DuckDB Data Model

DuckDB is the project state engine on both server and client.

Both Swift apps use DuckDB through `libduckdb` and the shared `PummelchenCore` C API wrapper. Runtime code should not shell out to the DuckDB command-line client for normal database reads, writes, migrations, health checks, client status intake, release state, world reset records, or Parquet exports.

## Server DuckDB

Recommended location:

```text
/var/minecraftai/<version>/runtime/data/pummelchen.duckdb
```

The server database should contain:

- Supported Minecraft server versions.
- Mod catalog.
- Candidate download records.
- Dependency records.
- Validation jobs.
- Headless client test jobs.
- Release metadata.
- Release manifests.
- Client status reports.
- Client inventory reports.
- Control events and acknowledgements.
- Audit log entries.

The server Swift app serializes in-process DuckDB access through the shared database wrapper and retries transient file-lock conflicts. This keeps live stats, release events, world reset records, and client report ingestion on one predictable database path.

### Mod Update Discovery

The server app stores mod repository pages and update scan results directly in DuckDB:

- `core.minecraft_server_versions`: one row per supported Minecraft server version, including live/staging status, NeoForge loader version, server address, and runtime folder.
- `core.mod_sources`: one active row per mod/source URL. A mod can have multiple rows when it exists on Modrinth, CurseForge, or another trusted source.
- `core.mod_update_scans`: one row per scan run, including checked URL count, candidate count, unresolved count, and scan status.
- `core.mod_update_scan_results`: one row per URL check, including provider, installed version, latest detected version, latest URL, status, and details.

Mod source rows, scan rows, and scan results carry `minecraft_version`, `loader`, and `loader_version` fields. This prevents 26.1.2 live data and 26.2 staging data from being mixed during update discovery and validation.

Client inventory is stored in `client.client_inventory_by_version` with a primary key of Minecraft version, client ID, section, and file name. The older `client.client_inventory` table remains a compatibility/latest snapshot, but version-aware reporting should use `reporting.v_client_inventory_by_minecraft_version`.

The scanner walks source URLs at a controlled rate, currently 5 URLs per 10 seconds by default. Modrinth is checked through its public API where possible. CurseForge and other web pages are fetched with normal HTTP requests and recorded as `blocked` or `unresolved` if an anti-bot page, missing metadata, or unsupported markup prevents reliable parsing.

## Client DuckDB

Recommended location:

```text
~/Library/Application Support/Pummelchen/client.duckdb
```

The client database should contain:

- Current installed release.
- Local file inventory.
- Download history.
- Sync run history.
- Checksum failures.
- Defaults inspection results.
- Mod download server and live update server endpoint health history.
- Manifest audit summaries for each sync run.
- Server notices.
- Client health reports queued for upload.

The client schema is owned by the macOS app and records applied versions in `client_schema_migrations`.
Current production schema version: `3`.

Core client tables:

- `client_state`: latest local values such as sync state, release IDs, last check, manifest counts, and last network protocol.
- `release_history`: releases seen and installed by the client.
- `sync_runs`: one row per status check or sync run.
- `sync_events`: bounded run-level diagnostics.
- `installed_files`: current verified inventory keyed by managed section and file name for compatibility with older local reports.
- `installed_files_by_version`: verified inventory keyed by Minecraft version, managed section, and file name.
- `client_supported_versions`: the Minecraft/NeoForge versions the client should install and keep ready.
- `client_defaults`: current status of memory, Java, shader, resource-pack, server-entry, and config defaults.
- `endpoint_status`: rolling download server and live update server health/latency history.
- `manifest_audits`: rolling manifest verification summary per sync.

The client database records Minecraft and NeoForge version fields on release history, sync runs, local inventory, defaults health, and manifest audits. This allows one macOS client installation to keep multiple server-version profiles ready without losing the ability to audit exactly which version a file or sync result belongs to.

The app keeps high-churn history bounded so the database stays small and predictable for normal players.

## Modeling Guidelines

- Use append-friendly event tables for audit history.
- Keep latest-state views for dashboards and GUI status.
- Store timestamps in UTC.
- Store release IDs as explicit strings.
- Store SHA256 checksums for all managed files.
- Keep client identity separate from player display names.
- Avoid storing secrets in DuckDB.
- Keep server DuckDB local to the VPS; clients communicate through authenticated APIs, not direct database access.
- Keep client DuckDB local to the macOS app support directory; it is for local inventory and sync state.

## Backup Rule

The live server DuckDB should be backed up before every release activation and before any destructive Minecraft world operation.

The repository `Live Backup` folder contains a point-in-time production snapshot. It is sensitive recovery data and must not be assumed to match the current live database. Operators should maintain current backups on the approved VPS or off-host backup path.
