# Operations Runbook

> **How to use this page**: Each section addresses a specific operational task. Commands assume you're on the VPS unless marked "on the Mac". Run health checks first when investigating any issue.

## Health Checks (Run These First)

```bash
# All services alive?
systemctl is-active nginx pummelchen-minecraft.service pummelchen-client-log-receiver.service pummelchen-live-stats.timer pummelchen-minecraft-metrics.service

# Nginx config valid?
nginx -t

# SQLite integrity OK?
sqlite3 /var/minecraft_mods/data/minecraft_mods.sqlite "PRAGMA integrity_check;"

# Public page responding?
curl -fsS http://127.0.0.1:7788/ >/dev/null

# Live stats feed active?
curl -fsS http://127.0.0.1:7788/live-stats.json >/dev/null

# Log receiver healthy?
curl -fsS http://127.0.0.1:7791/health

# Minecraft exporter up?
curl -fsS http://127.0.0.1:7792/metrics | grep pummelchen_minecraft_up

# Release pointer matches active release?
curl -fsS http://127.0.0.1:7792/metrics | grep pummelchen_release_pointer_matches_active
```

**Note**: `pummelchen-live-stats.service` is oneshot. It's expected to be `inactive` between timer runs while `pummelchen-live-stats.timer` remains `active`.

## Minecraft Server Control

```bash
systemctl start pummelchen-minecraft.service
systemctl stop pummelchen-minecraft.service
systemctl restart pummelchen-minecraft.service
journalctl -u pummelchen-minecraft.service -f
```

**Verify healthy boot**:
```bash
grep "Done (" /var/minecraft_26.1.2/logs/latest.log | tail -n 1
ss -ltnp | grep ':25565'
curl -fsS http://127.0.0.1:7792/metrics | grep 'pummelchen_minecraft_up 1'
```

## Pre-Session Network Check

Run before larger play sessions or after release promotions:

```bash
python3 scripts/load_preflight.py \
  --current-release-json http://91.99.176.243:7788/downloads/current-release.json \
  --status-clients 10
```

Expected: TCP check succeeds, `status_failed=0`, release pointer is `ok`.

## Regenerate Client Package

When client files are out of sync or after manual mod changes:

```bash
python3 scripts/fetch_client_runtime_assets.sh /var/minecraft_26.1.2
python3 scripts/daily_update.py --db data/minecraft_mods.sqlite --server-dir /var/minecraft_26.1.2 rebuild-client
python3 scripts/generate_status_site.py --db data/minecraft_mods.sqlite --output-dir site/public --server-dir /var/minecraft_26.1.2 --public-url http://91.99.176.243:7788
```

## Prune Old Releases

When disk space is low after test cycles:

```bash
python3 scripts/release_manager.py prune --keep 2
df -h /
du -xhd1 /var/minecraft_mods/releases | sort -h | tail
```

Keeps active release + 2 rollback releases. Each full release with ZIP+MRPack is large.

## Tropical Worldgen Bias

New worlds include `pummelchen-tropical-worldgen.zip`, a project datapack that overrides Terralith's Lithostitched overworld biome parameter list. It makes new terrain heavily favor bamboo jungles, jungle variants, tropical rainforest-style biomes, and nearby Terralith sakura valleys.

Rebuild this datapack after updating Terralith:

```bash
unzip -p /var/minecraft_26.1.2/mods/Terralith_26.1_v2.6.1_Neoforge.jar \
  data/minecraft/worldgen/multi_noise_biome_source_parameter_list/overworld.json \
  > /tmp/pummelchen-terralith-overworld.json
python3 scripts/build_tropical_worldgen_datapack.py \
  --source-overworld-json /tmp/pummelchen-terralith-overworld.json
bash scripts/validate_project.sh
```

This affects newly generated chunks and fresh worlds. Existing chunks keep their current biome layout.

## Rich Ore Veins

New worlds and newly generated chunks include `pummelchen-rich-ores.zip`, a project datapack that overrides vanilla configured ore features for overworld iron, gold, and diamonds. Placement attempts are unchanged; the individual vein size is larger when an ore vein is generated.

Current sizes:

| Feature | Vanilla | Pummelchen |
|---|---:|---:|
| `ore_iron` | 9 | 64 |
| `ore_iron_small` | 4 | 40 |
| `ore_gold` | 9 | 64 |
| `ore_gold_buried` | 9 | 64 |
| `ore_diamond_small` | 4 | 40 |
| `ore_diamond_medium` | 8 | 64 |
| `ore_diamond_large` | 12 | 64 |
| `ore_diamond_buried` | 8 | 64 |

Minecraft caps configured ore feature size at 64, so requested 10x values above 64 are clamped to the valid maximum.

Rebuild after changing the policy:

```bash
python3 scripts/build_rich_ores_datapack.py
bash scripts/validate_project.sh
```

## Check Server-Client Parity

```bash
comm -23 \
  <(find /var/minecraft_26.1.2/mods -maxdepth 1 -type f \( -name "*.jar" -o -name "*.zip" \) -printf "%f\n" | sort) \
  <(find /var/minecraft_26.1.2/client-package/mods -maxdepth 1 -type f \( -name "*.jar" -o -name "*.zip" \) -printf "%f\n" | sort)
```

**No output = healthy**. Any output means a server mod is missing from the client package → rebuild client.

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

## Validate Code After Deploy

```bash
bash scripts/validate_project.sh
```
