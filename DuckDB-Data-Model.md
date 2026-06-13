# DuckDB Data Model

DuckDB is the project state engine on both server and client.

Both Swift apps use DuckDB through `libduckdb` and the shared `PummelchenCore` C API wrapper. Runtime code should not shell out to the DuckDB command-line client for normal database reads, writes, migrations, health checks, client status intake, release state, world reset records, or Parquet exports.

## Server DuckDB

Recommended location:

```text
/opt/pummelchen-swift/runtime/data/pummelchen.duckdb
```

The server database should contain:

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
- nginx and WebTransport endpoint health history.
- Manifest audit summaries for each sync run.
- Server notices.
- Client health reports queued for upload.

The client schema is owned by the macOS app and records applied versions in `client_schema_migrations`.
Current production schema version: `2`.

Core client tables:

- `client_state`: latest local values such as sync state, release IDs, last check, manifest counts, and last network protocol.
- `release_history`: releases seen and installed by the client.
- `sync_runs`: one row per status check or sync run.
- `sync_events`: bounded run-level diagnostics.
- `installed_files`: current verified inventory keyed by managed section and file name.
- `client_defaults`: current status of memory, Java, shader, resource-pack, server-entry, and config defaults.
- `endpoint_status`: rolling nginx and WebTransport health/latency history.
- `manifest_audits`: rolling manifest verification summary per sync.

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

Current live backup copies are stored under the repository `Live Backup` folder and should also exist on the VPS backup path used by operations.
