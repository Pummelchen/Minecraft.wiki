# Operations

This page describes day-to-day administration for the Swift/DuckDB system.

## Health Checks

Server service:

```text
systemctl status pummelchen-swift-server.service --no-pager
```

nginx:

```text
systemctl status nginx --no-pager
nginx -t
```

Public API:

```text
curl https://pummelchen.91.99.176.243.nip.io/api/v1/status
```

Downloads:

```text
curl https://pummelchen.91.99.176.243.nip.io/downloads/current-release.json
```

NeoForge version feed:

```text
curl https://pummelchen.91.99.176.243.nip.io/api/v1/site/neoforge-version
```

The feed records the active loader version, the latest known NeoForge version for the Minecraft line, the Maven metadata URL, and the official NeoForged project URL:

```text
https://neoforged.net/
```

TLS:

```text
certbot certificates
systemctl list-timers certbot.timer --no-pager
certbot renew --dry-run
```

## Release Operations

Every release should have:

- Release ID.
- Creation timestamp.
- Activation timestamp.
- Minecraft version.
- Loader version.
- Client sync manifest.
- Client archive checksum.
- Modpack checksum.
- Release notes.

## Mod Update Checks

The server app can walk the stored mod source URLs and record update candidates in DuckDB:

```text
pummelchen-server mod-update-scan \
  --project-root /opt/pummelchen-swift/runtime \
  --duckdb /opt/pummelchen-swift/runtime/data/pummelchen.duckdb \
  --seed-from-tested-updates true \
  --max-urls-per-window 5 \
  --window-seconds 10
```

Use `--limit <n>` for a small smoke run. The production default throttle is 5 URLs per 10 seconds. Modrinth URLs use project metadata when possible. CurseForge URLs are stored and attempted, but challenge pages are recorded as blocked or unresolved rather than trusted as update data.

## DMG Headless Live Soak

After every new macOS DMG is created, run a clean headless client install test from that exact DMG. The test must verify Java repair/install, NeoForge install, client sync, login to the live Pummelchen Minecraft server, and at least 5 minutes connected without crashes.

The release directory must include:

```text
Pummelchen-Client-Installer.dmg.headless-live-soak.json
```

The Swift release pipeline validates this report against the DMG SHA256 and records passed runs in `core.headless_client_runs`. A DMG release without this report must not be activated.

## Safe World Operations

World operations must be explicit jobs.

Required safeguards:

- Confirm destructive actions explicitly.
- Stop the Minecraft server before replacing world data.
- Back up the current world first.
- Install required datapacks before startup.
- Reapply required gamerules.
- Pregenerate the configured spawn radius.
- Verify no stray force-loaded chunks remain.
- Record the job result in DuckDB.

## Static Website

The website is served from:

```text
/opt/pummelchen-swift/runtime/site/public
```

It may include:

- Main server monitor page.
- Failed mods page.
- Tested updates data.
- Live stats data.
- Current release data.

The main public URL is:

```text
https://pummelchen.91.99.176.243.nip.io
```

HTTP access for the hostname, raw IP port `80`, and old port `7788` redirects to HTTPS. Application content should only be served over HTTPS.

## Logs

Important logs:

```text
journalctl -u pummelchen-swift-server.service
/var/log/nginx/pummelchen_swift_access.log
/var/log/nginx/pummelchen_swift_error.log
/var/log/nginx/pummelchen_swift_ssl_access.log
/var/log/nginx/pummelchen_swift_ssl_error.log
/var/log/letsencrypt/letsencrypt.log
```
