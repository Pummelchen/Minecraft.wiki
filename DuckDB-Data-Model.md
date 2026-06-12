# DuckDB Data Model

DuckDB is the project state engine on both server and client.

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
- Server notices.
- Client health reports queued for upload.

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
