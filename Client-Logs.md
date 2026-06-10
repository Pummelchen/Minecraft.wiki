# Client Logs

> **Purpose**: Collect diagnostic data from remote macOS clients. Two streams — crash/log bundles (uploaded on demand or automatically) and installer telemetry (streamed during install). Both help diagnose issues without needing screen-sharing with the player.

## Upload Pipeline

```
Mac Client Doctor → redacts paths/tokens → ZIP bundle
  → POST to http://91.99.176.243:7788/client-logs/upload (token-protected)
  → Nginx proxies to 127.0.0.1:7791
  → client_log_receiver.py stores bundle
  → indexed in SQLite table client_log_uploads
```

```
DMG Installer → step-by-step events
  → POST to http://91.99.176.243:7788/client-logs/installer-event
  → Nginx proxies to 127.0.0.1:7791
  → recorded in client_installer_sessions + client_installer_events
```

## Storage

| Path | Contents |
|---|---|
| `/var/minecraft_mods/client_log_uploads/YYYY/MM/DD/` | Diagnostic ZIP bundles |
| `client_log_uploads` table | Upload index (timestamp, client_id, crash headline, path) |
| `client_installer_sessions` table | Install sessions (start, completion, status, release) |
| `client_installer_events` table | Per-step installer events with optional log excerpts |

## Useful Queries

```bash
# Recent crash uploads
sqlite3 data/minecraft_mods.sqlite \
  "SELECT uploaded_at, client_id, crash_headline, stored_path FROM client_log_uploads ORDER BY uploaded_at DESC LIMIT 20;"

# Recent installer sessions
sqlite3 data/minecraft_mods.sqlite \
  "SELECT first_seen_at, completed_at, status, release_id, event_count FROM client_installer_sessions ORDER BY first_seen_at DESC LIMIT 20;"

# Failed installs with log excerpts
sqlite3 data/minecraft_mods.sqlite \
  "SELECT received_at, session_id, message, substr(log_excerpt, 1, 500) FROM client_installer_events WHERE status='failed' ORDER BY received_at DESC LIMIT 20;"
```

## Security Properties

| Property | Implementation |
|---|---|
| Upload auth | Shared token required (403 on bad token) |
| Size limit | 25 MB upload, 96 KB installer event |
| Network | Receiver is localhost-only, proxied by Nginx |
| Content | Receiver never extracts ZIP contents |
| Redaction | Client Doctor strips home paths and token patterns |
| Failure events | Only redacted log excerpt, not full bundle |
| Service isolation | systemd-sandboxed with restricted write paths |

## Retention

| Item | Policy |
|---|---|
| Diagnostic ZIPs | Removed after 30 days |
| Partial `.upload-*` files | Removed after 1 hour |
| Empty upload directories | Pruned |
| SQLite metadata | Retained indefinitely |

Cleanup runs automatically during release cleanup. Manual trigger:

```bash
python3 scripts/release_manager.py cleanup --dry-run
python3 scripts/release_manager.py cleanup
```

## Installer Telemetry Design

The first event (`app_started`) is sent **synchronously** by the Swift app so a direct startup failure leaves an incomplete session record. Subsequent bootstrap and managed-installer events are best-effort and never block a working install if telemetry is temporarily unavailable. This ensures failed installs are always visible even when the VPS is briefly unreachable.
