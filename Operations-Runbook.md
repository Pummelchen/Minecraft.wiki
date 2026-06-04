# Operations Runbook

Run these commands on the VPS unless noted otherwise.

## Health Checks

```bash
systemctl is-active nginx pummelchen-client-log-receiver.service pummelchen-live-stats.timer
nginx -t
sqlite3 /var/minecraft_mods/data/minecraft_mods.sqlite "PRAGMA integrity_check;"
curl -fsS http://127.0.0.1:7788/ >/dev/null
curl -fsS http://127.0.0.1:7788/live-stats.json >/dev/null
curl -fsS http://127.0.0.1:7791/health
```

`pummelchen-live-stats.service` is a oneshot service. It is expected to be
inactive between timer runs while `pummelchen-live-stats.timer` remains active.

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

## Validate Client Sync Manifest

```bash
curl -fsS http://91.99.176.243:7788/downloads/client-sync-manifest.tsv \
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
python3 -m py_compile scripts/*.py
bash -n /var/minecraft_26.1.2/client-package/Install\ Mods.command \
  /var/minecraft_26.1.2/client-package/tools/pummelchen-auto-update.sh \
  /var/minecraft_26.1.2/client-package/tools/pummelchen-client-doctor.sh
nginx -t
```
