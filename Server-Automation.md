# Server Automation

> **Why automation**: The daily update pipeline runs unattended. It must be safe enough that a failed test never corrupts the live server, and deterministic enough that results are reproducible.

## Automated Jobs

### Daily Update Pipeline (cron)

| Property | Value |
|---|---|
| Cron file | `/etc/cron.d/pummelchen-daily-update` |
| Schedule | `0 12 * * *` (noon UTC daily) |
| Entry script | `scripts/run_daily_release_pipeline.sh` |
| Main logic | `scripts/daily_release_pipeline.py` |
| Concurrency | `flock` prevents overlapping runs |

**What it does each run**:
- Scans up to 40 tracker rows for compatible new mod releases
- Applies up to 5 passing updates through isolated acceptance testing
- Creates a backup snapshot before changes
- Runs the 10-mod pyramid acceptance chain on a staging copy
- Runs headless client join test on the top accepted block
- Rebuilds and validates the client package in isolation
- Creates and activates an immutable release
- Regenerates the status site
- Runs cleanup and writes backup ZIPs

### Status Site Regeneration (cron)

| Property | Value |
|---|---|
| Cron file | `/etc/cron.d/pummelchen-status-site` |
| Schedule | `*/5 * * * *` (every 5 minutes) |
| Concurrency | `flock` prevents overlapping generations |
| Output | `/var/minecraft_mods/site/public/index.html` |

**What it generates**: Server metadata, VPS stats, tested update log (7-day rolling window), grouped active mod lists, client-side extras, and Mac installer instructions.

### Live Stats Feed (systemd timer)

| Property | Value |
|---|---|
| Timer | `pummelchen-live-stats.timer` |
| Service | `pummelchen-live-stats.service` (oneshot) |
| Interval | Every 10 seconds |
| Output | `/var/minecraft_mods/site/public/live-stats.json` |

The browser polls this JSON to render CPU, RAM, disk, and package metadata graphs without page reload. The service is oneshot — it's expected to be inactive between timer fires.

## Manual Commands

```bash
# Dry run (what would the updater do?)
cd /var/minecraft_mods
python3 scripts/daily_update.py --db data/minecraft_mods.sqlite --server-dir /var/minecraft_26.1.2 scan-apply --dry-run --limit 20 --trigger manual-dry-run

# Manual apply
python3 scripts/daily_update.py --db data/minecraft_mods.sqlite --server-dir /var/minecraft_26.1.2 scan-apply --trigger manual

# Rebuild client package only
python3 scripts/daily_update.py --db data/minecraft_mods.sqlite --server-dir /var/minecraft_26.1.2 rebuild-client

# Regenerate status site
python3 scripts/generate_status_site.py --db data/minecraft_mods.sqlite --output-dir site/public --server-dir /var/minecraft_26.1.2 --public-url http://91.99.176.243:7788
```
