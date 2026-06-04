# Server Automation

## Daily Update Job

Cron file:

```text
/etc/cron.d/pummelchen-daily-update
```

Schedule:

```text
12:00 UTC daily
```

Behavior:

- Uses `flock` to avoid overlapping update runs.
- Scans up to 40 tracker rows.
- Applies up to 5 passing updates.
- Creates a backup snapshot.
- Resolves current compatible releases.
- Tests candidates one by one.
- Rolls back failed candidates.
- Rebuilds client package and MRPack for accepted updates.
- Logs visible successful update events for the website.

Manual dry run:

```bash
cd /var/minecraft_mods
python3 scripts/daily_update.py \
  --db data/minecraft_mods.sqlite \
  --server-dir /var/minecraft_26.1.2 \
  scan-apply \
  --dry-run \
  --limit 20 \
  --trigger manual-dry-run
```

Manual apply:

```bash
python3 scripts/daily_update.py \
  --db data/minecraft_mods.sqlite \
  --server-dir /var/minecraft_26.1.2 \
  scan-apply \
  --trigger manual
```

## Status Site Job

Cron file:

```text
/etc/cron.d/pummelchen-status-site
```

Schedule:

```text
Every 5 minutes
```

Behavior:

- Uses `flock` to avoid overlapping generations.
- Reads SQLite and current VPS stats.
- Writes `/var/minecraft_mods/site/public/index.html`.
- Writes `/downloads/client-sync-manifest.tsv`.
- Links current client package artifacts into `/downloads`.

## Live Stats Timer

Systemd timer:

```text
pummelchen-live-stats.timer
```

Schedule:

```text
Every 30 seconds
```

Behavior:

- Writes `/var/minecraft_mods/site/public/live-stats.json`.
- Maintains short history for browser-side mini charts.
