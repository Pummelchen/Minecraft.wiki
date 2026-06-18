# Operations

This page describes day-to-day administration for the Swift/DuckDB system.

## Health Checks

Server service:

```text
systemctl status MCPummelchenModServer.service --no-pager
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
MCPummelchenModServer mod-update-scan \
  --project-root /opt/pummelchen-swift/runtime \
  --duckdb /opt/pummelchen-swift/runtime/data/pummelchen.duckdb \
  --seed-from-tested-updates true \
  --max-urls-per-window 5 \
  --window-seconds 10
```

Use `--limit <n>` for a small smoke run. The production default throttle is 5 URLs per 10 seconds. Modrinth URLs use project metadata when possible. CurseForge URLs are stored and attempted, but challenge pages are recorded as blocked or unresolved rather than trusted as update data.

The daily lunch UTC scan must run with all supported Minecraft versions enabled. It covers server mods, client mods, shaders, resource packs, configuration files, and failed/rejected candidates. Results are stored in DuckDB and served to the website tables; `Server Mods`, `Client Mods`, and `Failed Mods` should show current database-backed status after the scan.

## DMG Headless Live Soak

After every new macOS DMG is created, run a clean headless client install test from that exact DMG. The test must verify Java repair/install, NeoForge install, client sync, first-player defaults, login to the live Pummelchen Minecraft server, and at least 5 minutes connected without crashes.

The release directory must include:

```text
MCPummelchenModClient.dmg.headless-live-soak.json
```

Use the Swift runner to produce it:

```text
pummelchen-headless-soak --dmg <MCPummelchenModClient.dmg> --release-id <release_id> --server-address 91.99.176.243:25565
```

By default, the runner validates the app bundle, creates isolated Minecraft and Pummelchen home folders, runs the bundled sync helper, checks local DuckDB state, verifies every managed manifest file, confirms shader/resource-pack/config defaults, ensures the server list contains exactly one Pummelchen entry, prepares HeadlessMC plus HMC-Specifics, starts NeoForge from the isolated synced directory, quick-joins the live server, and blocks for the full soak duration. HeadlessMC account/cache state persists in `~/Library/Application Support/Pummelchen/headlessmc`; the Minecraft game directory remains fresh for each soak. The built-in runner defaults to `--suppress-gui true`, does not ask HeadlessMC to display a GUI, and requests a small 320x240 window if the renderer still creates one. Use `--suppress-gui false` only for visual debugging. The optional `--headless-command` override receives `PUMMELCHEN_SOAK_MINECRAFT_DIR`, `PUMMELCHEN_SOAK_HOME`, `PUMMELCHEN_SOAK_JAVA`, `PUMMELCHEN_SOAK_SERVER_ADDRESS`, `PUMMELCHEN_SOAK_DURATION_SECONDS`, and `PUMMELCHEN_SOAK_SUPPRESS_GUI`.

The DMG build script invokes the runner automatically when `PUMMELCHEN_RELEASE_ID` is set. Production DMG builds should also set `PUMMELCHEN_REQUIRE_HEADLESS_SOAK=true` so the build fails if the headless soak is not configured.

The Swift release pipeline validates this report against the DMG SHA256 and records passed runs in `core.headless_client_runs`. A DMG release without a passed `new_player_setup` block and a passed live soak must not be activated.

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
journalctl -u MCPummelchenModServer.service
/var/log/nginx/pummelchen_swift_access.log
/var/log/nginx/pummelchen_swift_error.log
/var/log/nginx/pummelchen_swift_ssl_access.log
/var/log/nginx/pummelchen_swift_ssl_error.log
/var/log/letsencrypt/letsencrypt.log
```
