# Troubleshooting

## Website Down

```bash
systemctl status nginx --no-pager
nginx -t
tail -n 100 /var/log/nginx/pummelchen_error.log
curl -fsS http://127.0.0.1:7788/
```

Regenerate site:

```bash
cd /var/minecraft_mods
python3 scripts/generate_status_site.py \
  --db data/minecraft_mods.sqlite \
  --output-dir site/public \
  --server-dir /var/minecraft_26.1.2 \
  --public-url http://91.99.176.243:7788
```

## Client Auto-Update Fails

On the Mac:

```bash
~/Library/Application\ Support/Pummelchen/bin/pummelchen-auto-update.sh --check-only
tail -n 100 ~/Library/Logs/Pummelchen/auto-update*.log
```

On the VPS:

```bash
curl -fsS http://127.0.0.1:7788/downloads/client-sync-manifest.tsv | head
find /var/minecraft_mods/site/public/downloads/client-files -type l | head
```

## Client Logs Not Uploading

On the VPS:

```bash
systemctl status pummelchen-client-log-receiver.service --no-pager
curl -fsS http://127.0.0.1:7791/health
tail -n 100 /var/log/nginx/pummelchen_error.log
```

Bad token behavior should return 403, not 200.

## Daily Update Failed

```bash
tail -n 200 /var/minecraft_mods/logs/daily_update.log
sqlite3 /var/minecraft_mods/data/minecraft_mods.sqlite \
  "SELECT run_label, started_at, completed_at, status, notes FROM update_runs ORDER BY id DESC LIMIT 5;"
sqlite3 /var/minecraft_mods/data/minecraft_mods.sqlite \
  "SELECT event_type, status, new_file_name, notes FROM update_events ORDER BY id DESC LIMIT 20;"
```

Failed candidate files should be under:

```text
/var/minecraft_26.1.2/mods.failed/<test-label>/
```

Previous files should be restored to `/var/minecraft_26.1.2/mods`.

## Package Drift

Check server-client parity:

```bash
comm -23 \
  <(find /var/minecraft_26.1.2/mods -maxdepth 1 -type f \( -name "*.jar" -o -name "*.zip" \) -printf "%f\n" | sort) \
  <(find /var/minecraft_26.1.2/client-package/mods -maxdepth 1 -type f \( -name "*.jar" -o -name "*.zip" \) -printf "%f\n" | sort)
```

If output appears, rebuild the client package and regenerate the site.
