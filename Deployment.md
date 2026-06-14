# Deployment

This page describes the Swift/DuckDB deployment shape.

## Repository Layout

```text
Client App
Server App
Live Backup
```

## VPS Runtime Layout

Recommended root:

```text
/opt/pummelchen-swift
```

Recommended subpaths:

```text
/opt/pummelchen-swift/bin
/opt/pummelchen-swift/runtime
/opt/pummelchen-swift/runtime/data
/opt/pummelchen-swift/runtime/site/public
```

## Build Server Binary

On Debian 13:

```text
swift build -c release \
  --package-path "/opt/pummelchen-swift/Server App/PummelchenServer" \
  --product pummelchen-server
```

Install binary:

```text
install -m 0755 \
  "/opt/pummelchen-swift/Server App/PummelchenServer/.build/release/pummelchen-server" \
  /opt/pummelchen-swift/bin/pummelchen-server
```

## Smoke Test

```text
/opt/pummelchen-swift/bin/pummelchen-server smoke \
  --project-root /opt/pummelchen-swift/runtime
```

## Release Activation

The Swift server app owns release activation. An activated release updates:

- `downloads/current-release.json`.
- `downloads/current-release.txt`.
- Root download links for the macOS DMG, client ZIP, MRPack, and checksum sidecars.
- The tested-updates JSON feed served by nginx.

When a release includes `Pummelchen-Client-Installer.dmg`, `current-release.json` must include both `dmg_url` and `dmg_sha256`. The macOS client uses those fields as the app self-update contract: it stages a verified replacement from the DMG, exits, installs the new app bundle, and relaunches itself when its bundle `PummelchenReleaseID` is older than the active server release.

Every new `Pummelchen-Client-Installer.dmg` must pass the DMG headless live-soak gate before release activation. The required report is:

```text
Pummelchen-Client-Installer.dmg.headless-live-soak.json
```

Generate the report with the Swift runner:

```text
pummelchen-headless-soak --dmg <Pummelchen-Client-Installer.dmg> --release-id <release_id> --server-address 91.99.176.243:25565
```

The runner mounts the DMG, copies the app into an isolated work directory, validates the app bundle, runs the bundled sync helper, verifies managed Java and NeoForge, prepares HeadlessMC plus HMC-Specifics, launches NeoForge with `--quickPlayMultiplayer`, scans logs/crash reports, and writes the release-gate report beside the DMG. HeadlessMC account/cache state persists in `~/Library/Application Support/Pummelchen/headlessmc`; the Minecraft game directory remains fresh for each soak. The built-in runner defaults to `--suppress-gui true`, does not ask HeadlessMC to display a GUI, and requests a small 320x240 window if the renderer still creates one. Use `--suppress-gui false` only for visual debugging. `--headless-command` remains available only as an override.

For production DMG builds, set `PUMMELCHEN_RELEASE_ID` and `PUMMELCHEN_REQUIRE_HEADLESS_SOAK=true` so the build script runs this gate automatically and fails if it is not configured.

The report must match the generated DMG SHA256 and prove that a clean install from the DMG repaired/installed Java, installed NeoForge, synced the client pack, created local DuckDB state, verified every managed file by SHA-256 and size, applied required shader/resource-pack/config defaults, added exactly one Pummelchen server entry, logged into `91.99.176.243:25565`, stayed connected for at least 300 seconds, and produced zero crash reports or fatal log entries. The Swift release pipeline rejects the release if this report is missing, does not contain `new_player_setup.status = passed`, or fails any required setup assertion.

Build the Debian server binary on the VPS. Do not copy a macOS build to `/opt/pummelchen-swift/bin`.

## Start Service

```text
systemctl enable --now pummelchen-swift-server.service
```

## Verify

```text
systemctl is-active pummelchen-swift-server.service
systemctl is-active nginx.service
curl http://127.0.0.1:8787/api/v1/status
curl http://127.0.0.1/api/v1/status
curl https://pummelchen.91.99.176.243.nip.io/api/v1/status
curl https://pummelchen.91.99.176.243.nip.io/api/v1/transport/webtransport/preflight
ss -lntup | grep -E ':(443|8787)'
```

## Public URLs

```text
https://pummelchen.91.99.176.243.nip.io/
https://pummelchen.91.99.176.243.nip.io/api/v1/status
https://pummelchen.91.99.176.243.nip.io/downloads/current-release.json
```

Raw HTTP/IP access is redirect-only. Application content is served from the HTTPS hostname.

## Domain And TLS

The live HTTPS hostname is:

```text
pummelchen.91.99.176.243.nip.io
```

The hostname resolves through nip.io to `91.99.176.243`. Do not use `pummelchen.nip.io` unless a real DNS record is added elsewhere; it does not resolve to the VPS.

Certificate management:

```text
certbot certificates
systemctl status certbot.timer --no-pager
certbot renew --dry-run
```

nginx uses the full browser chain:

```text
/etc/letsencrypt/live/pummelchen.91.99.176.243.nip.io/fullchain.pem
/etc/letsencrypt/live/pummelchen.91.99.176.243.nip.io/privkey.pem
```

The Swift WebTransport service uses the leaf certificate plus the public key pin advertised by HTTPS preflight:

```text
/etc/letsencrypt/live/pummelchen.91.99.176.243.nip.io/cert.pem
/etc/letsencrypt/live/pummelchen.91.99.176.243.nip.io/privkey.pem
```

The certificate currently expires on `2026-09-10` and is renewed by `certbot.timer`.
