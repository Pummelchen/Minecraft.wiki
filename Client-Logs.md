# Client Logs

Client logs are collected by Pummelchen Client Doctor.

## Upload Endpoint

Public nginx endpoint:

```text
http://91.99.176.243:7788/client-logs/upload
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

Useful query:

```bash
sqlite3 /var/minecraft_mods/data/minecraft_mods.sqlite \
  "SELECT uploaded_at, client_id, crash_headline, stored_path FROM client_log_uploads ORDER BY uploaded_at DESC LIMIT 20;"
```

## Security Properties

- Nginx allows POST only.
- Upload size is limited to 25 MB.
- Receiver is localhost-only behind nginx.
- Uploads require a shared token.
- Receiver does not extract zip contents.
- Service is systemd-sandboxed with restricted write paths.
- Client Doctor redacts local home paths and common token patterns.

## Retention

No automatic retention policy is currently implemented. For 100 clients, add a
retention job such as:

- Keep all uploads for 14 days.
- Keep crash-headline metadata in SQLite longer.
- Prune zip bundles older than the retention window.
- Alert if upload storage grows unexpectedly.
