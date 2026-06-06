# Client Logs

Client logs are collected by Pummelchen Client Doctor. The Mac installer also
streams lightweight setup events so incomplete installs, direct startup
failures, and successful setup timestamps are visible without waiting for a
crash bundle.

## Upload Endpoint

Public nginx endpoint:

```text
http://91.99.176.243:7788/client-logs/upload
```

Installer event endpoint:

```text
http://91.99.176.243:7788/client-logs/installer-event
```

Internal receiver:

```text
127.0.0.1:7791
```

Systemd service:

```text
pummelchen-client-log-receiver.service
```

## Storage

Uploaded diagnostic bundles are stored under:

```text
/var/minecraft_mods/client_log_uploads/YYYY/MM/DD/
```

SQLite index:

```text
client_log_uploads
```

Installer telemetry tables:

```text
client_installer_sessions
client_installer_events
```

Useful query:

```bash
sqlite3 /var/minecraft_mods/data/minecraft_mods.sqlite \
  "SELECT uploaded_at, client_id, crash_headline, stored_path FROM client_log_uploads ORDER BY uploaded_at DESC LIMIT 20;"
```

Recent installer sessions:

```bash
sqlite3 /var/minecraft_mods/data/minecraft_mods.sqlite \
  "SELECT first_seen_at, completed_at, status, release_id, event_count, latest_message FROM client_installer_sessions ORDER BY first_seen_at DESC LIMIT 20;"
```

Recent installer failures with log excerpts:

```bash
sqlite3 /var/minecraft_mods/data/minecraft_mods.sqlite \
  "SELECT received_at, session_id, message, substr(log_excerpt, 1, 500) FROM client_installer_events WHERE status='failed' ORDER BY received_at DESC LIMIT 20;"
```

## Security Properties

- Nginx allows POST only.
- Upload size is limited to 25 MB.
- Installer event size is limited to 96 KB at the receiver and 128 KB at Nginx.
- Receiver is localhost-only behind nginx.
- Uploads require a shared token.
- Installer events are small bounded posts so app-start can be recorded before
  the client package token exists.
- Receiver does not extract zip contents.
- Service is systemd-sandboxed with restricted write paths.
- Client Doctor redacts local home paths and common token patterns.
- Installer failure events include only a redacted recent log excerpt, not the
  full diagnostic bundle.

## Retention

Release cleanup implements the active retention policy:

- Diagnostic ZIP uploads older than 30 days are removed.
- Stale `.upload-*` partial upload files older than one hour are removed.
- Empty upload date directories are pruned.
- SQLite upload metadata remains available for review.

Run manually:

```bash
cd /var/minecraft_mods
python3 scripts/release_manager.py cleanup --dry-run
python3 scripts/release_manager.py cleanup
```
