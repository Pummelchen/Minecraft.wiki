# Troubleshooting

> **How to use this page**: Find the symptom that matches your situation, then follow the diagnostic commands to identify the root cause. Each section includes the decision logic for choosing the right fix.

## Symptom: Website Down

**Diagnostic path**: Check Nginx first (serves the site), then regenerate if needed.

```bash
systemctl status nginx --no-pager
nginx -t
tail -n 100 /var/log/nginx/pummelchen_error.log
curl -fsS http://127.0.0.1:7788/
```

**Fix — regenerate site**:
```bash
python3 scripts/generate_status_site.py \
  --db data/minecraft_mods.sqlite \
  --output-dir site/public \
  --server-dir /var/minecraft_26.1.2 \
  --public-url http://91.99.176.243:7788
```

## Symptom: Client Auto-Update Fails

**Diagnostic path**: Check client-side first (logs), then VPS-side (manifest availability).

**On the Mac**:
```bash
~/Library/Application\ Support/Pummelchen/bin/pummelchen-auto-update.sh --check-only
tail -n 100 ~/Library/Logs/Pummelchen/auto-update*.log
```

**On the VPS**:
```bash
curl -fsS http://127.0.0.1:7788/downloads/client-sync-manifest.tsv | head
find /var/minecraft_mods/site/public/downloads/client-files -type l | head
```

**Root causes**: Missing manifest (rebuild client), broken symlinks (regenerate site), network issues (check firewall).

## Symptom: Client Launch Shows "Error Loading Mods"

**Diagnostic path**: Sync → validate dependencies → check resource pack metadata → smoke test.

**On the Mac**:
```bash
# Force sync first
~/Library/Application\ Support/Pummelchen/bin/pummelchen-auto-update.sh

# Validate dependencies
python3 scripts/check_client_mod_dependencies.py "$HOME/Library/Application Support/minecraft/mods" --minecraft-version 26.1.2 --neoforge-version 26.1.2.71

# Repair resource pack metadata
python3 scripts/sanitize_resource_pack_metadata.py "$HOME/Library/Application Support/minecraft" --write

# Smoke test
python3 scripts/macos_client_launch_smoke.py --timeout 600
```

**Decision tree for common failures**:

| Error | Root cause | Fix |
|---|---|---|
| Missing required mod | Dependency not in client package | Add to server client package, rebuild, release, sync |
| Wrong Minecraft range | Mod not compatible with 26.1.2 | Replace mod or mark `awaiting_compatible_release`/`failed` |
| Pack metadata crash | `pack.mcmeta` schema drift | Run `sanitize_resource_pack_metadata.py`, rebuild, release |

## Symptom: Client Logs Not Uploading

**Diagnostic path**: Check receiver service, then Nginx proxy, then auth token.

```bash
systemctl status pummelchen-client-log-receiver.service --no-pager
curl -fsS http://127.0.0.1:7791/health
tail -n 100 /var/log/nginx/pummelchen_error.log
```

**Key check**: Bad token should return 403, not 200. If uploads return 200 with bad token, the receiver's auth check is broken.

## Symptom: Daily Update Failed

**Diagnostic path**: Check logs, then update run history, then quarantined files.

```bash
tail -n 200 /var/minecraft_mods/logs/daily_update.log

sqlite3 data/minecraft_mods.sqlite \
  "SELECT run_label, started_at, completed_at, status, notes FROM update_runs ORDER BY id DESC LIMIT 5;"

sqlite3 data/minecraft_mods.sqlite \
  "SELECT event_type, status, new_file_name, notes FROM update_events ORDER BY id DESC LIMIT 20;"
```

**Check quarantined files**: Failed candidates should be under `/var/minecraft_26.1.2/mods.failed/<test-label>/`. Previous files should be restored to `/var/minecraft_26.1.2/mods`.

## Symptom: Package Drift (Server-Client Mismatch)

**Diagnostic path**: Compare server and client mod directories.

```bash
comm -23 \
  <(find /var/minecraft_26.1.2/mods -maxdepth 1 -type f \( -name "*.jar" -o -name "*.zip" \) -printf "%f\n" | sort) \
  <(find /var/minecraft_26.1.2/client-package/mods -maxdepth 1 -type f \( -name "*.jar" -o -name "*.zip" \) -printf "%f\n" | sort)
```

**If output appears**: Rebuild client package and regenerate site. Also validate:

```bash
python3 scripts/check_client_mod_dependencies.py /var/minecraft_26.1.2/client-package --minecraft-version 26.1.2 --neoforge-version 26.1.2.71
python3 scripts/sanitize_resource_pack_metadata.py /var/minecraft_26.1.2/client-package
```
