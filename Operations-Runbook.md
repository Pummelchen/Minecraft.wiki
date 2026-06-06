# Operations Runbook

Run these commands on the VPS unless noted otherwise.

## Health Checks

```bash
systemctl is-active nginx pummelchen-minecraft.service pummelchen-client-log-receiver.service pummelchen-live-stats.timer pummelchen-minecraft-metrics.service
nginx -t
sqlite3 /var/minecraft_mods/data/minecraft_mods.sqlite "PRAGMA integrity_check;"
curl -fsS http://127.0.0.1:7788/ >/dev/null
curl -fsS http://127.0.0.1:7788/live-stats.json >/dev/null
curl -fsS http://127.0.0.1:7791/health
curl -fsS http://127.0.0.1:7792/metrics | grep pummelchen_minecraft_up
curl -fsS http://127.0.0.1:7792/metrics | grep pummelchen_release_pointer_matches_active
```

`pummelchen-live-stats.service` is a oneshot service. It is expected to be
inactive between timer runs while `pummelchen-live-stats.timer` remains active.

## Minecraft Service

```bash
systemctl start pummelchen-minecraft.service
systemctl stop pummelchen-minecraft.service
systemctl restart pummelchen-minecraft.service
journalctl -u pummelchen-minecraft.service -f
```

Expected healthy boot evidence:

```bash
grep "Done (" /var/minecraft_26.1.2/logs/latest.log | tail -n 1
ss -ltnp | grep ':25565'
curl -fsS http://127.0.0.1:7792/metrics | grep 'pummelchen_minecraft_up 1'
```

## Pre-Session Network Check

Run before larger sessions and after release promotions:

```bash
cd /var/minecraft_mods
python3 scripts/load_preflight.py \
  --current-release-json http://91.99.176.243:7788/downloads/current-release.json \
  --status-clients 10
```

Expected result:

- TCP check succeeds.
- Status burst has `status_failed=0`.
- Release pointer is `ok`.

## Regenerate Client Package

```bash
cd /var/minecraft_mods
python3 scripts/fetch_client_runtime_assets.sh /var/minecraft_26.1.2
python3 scripts/daily_update.py \
  --db data/minecraft_mods.sqlite \
  --server-dir /var/minecraft_26.1.2 \
  rebuild-client
python3 scripts/generate_status_site.py \
  --db data/minecraft_mods.sqlite \
  --output-dir site/public \
  --server-dir /var/minecraft_26.1.2 \
  --public-url http://91.99.176.243:7788
```

## Prune Old Release Artifacts

```bash
cd /var/minecraft_mods
python3 scripts/release_manager.py prune --keep 2
df -h /
du -xhd1 /var/minecraft_mods/releases | sort -h | tail
```

This keeps the active release plus two inactive rollback releases and removes
older generated release directories/public links. Use it after repeated test
release builds if root disk free space drops unexpectedly.

## Validate Client Sync Manifest

```bash
release_id=$(curl -fsS http://91.99.176.243:7788/downloads/current-release.json \
  | python3 -c 'import json,sys; print(json.load(sys.stdin)["release_id"])')
curl -fsS "http://91.99.176.243:7788/downloads/releases/$release_id/client-sync-manifest.tsv" \
  | awk 'BEGIN{mods=0;rp=0;sp=0}
         $1=="mods"{mods++}
         $1=="resourcepacks"{rp++}
         $1=="shaderpacks"{sp++}
         END{print "mods=" mods; print "resourcepacks=" rp; print "shaderpacks=" sp}'
```

## Check Server-Client Parity

```bash
comm -23 \
  <(find /var/minecraft_26.1.2/mods -maxdepth 1 -type f \( -name "*.jar" -o -name "*.zip" \) -printf "%f\n" | sort) \
  <(find /var/minecraft_26.1.2/client-package/mods -maxdepth 1 -type f \( -name "*.jar" -o -name "*.zip" \) -printf "%f\n" | sort)
```

No output means every active server mod/datapack file is present in the client
package.

## Validate Code After Deploy

```bash
cd /var/minecraft_mods
bash scripts/validate_project.sh
```
