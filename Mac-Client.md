# Mac Client

Target clients are macOS Apple Silicon M2/M3+ machines.

## Install Path

Users download the DMG from:

```text
http://91.99.176.243:7788/downloads/Pummelchen-Client-Installer.dmg
```

The DMG is intentionally small. It contains a native progress-window installer
that resolves the active release, shows the current release ID, shows how many
mods/resource packs/shader packs are planned, downloads the current verified
client ZIP from the VPS on first install, verifies SHA256, runs
`client-package/Install Mods.command`, and opens Minecraft when the client is
ready. Version 1.2 also reports installer lifecycle events to the VPS from app
startup through final success/failure.

The DMG is unsigned and not notarized because the project has no Apple Developer
account. First launch therefore uses the normal macOS manual override path. The
installer still verifies the downloaded client ZIP and per-file sync payloads by
SHA256 before installing files.

## Installer Responsibilities

- Verify Apple Silicon architecture.
- Show visible progress and the log path.
- Report `app_started` before the bootstrap shell script starts.
- Resolve `/downloads/current-release.json`.
- Show planned mod/resource/shader counts.
- Report each visible setup step to `/client-logs/installer-event`.
- Download the about-1 GB client ZIP on first install.
- Install or reuse Java 25.
- Sync mods, resource packs, and shader packs.
- Repair known resource-pack metadata schema drift before package rebuilds on
  the VPS.
- Install the NeoForge client profile.
- Add `Pummelchen Server` to `servers.dat`.
- Install the background LaunchAgent updater.
- Install `Pummelchen Minecraft.command`.
- Install `Pummelchen Send Logs.command`.
- Write state into `~/Library/Application Support/minecraft/.pummelchen`.
- Record a completed setup timestamp in SQLite when the full install succeeds.
- Send a redacted recent log excerpt immediately when a setup error is observed.

## Installer Telemetry

Endpoint:

```text
http://91.99.176.243:7788/client-logs/installer-event
```

SQLite tables:

```text
client_installer_sessions
client_installer_events
```

Useful query:

```bash
sqlite3 /var/minecraft_mods/data/minecraft_mods.sqlite \
  "SELECT first_seen_at, completed_at, status, release_id, event_count, latest_message FROM client_installer_sessions ORDER BY first_seen_at DESC LIMIT 20;"
```

The first event is sent synchronously by the native app so a direct startup
failure leaves an incomplete remote session. Bootstrap and managed-installer
events are best-effort and never block a working install if telemetry is
temporarily unavailable.

## Auto-Updater

Installed path:

```text
~/Library/Application Support/Pummelchen/bin/pummelchen-auto-update.sh
```

The updater first reads:

```text
http://91.99.176.243:7788/downloads/current-release.json
```

Then it syncs from the release-pinned manifest:

```text
http://91.99.176.243:7788/downloads/releases/<release-id>/client-sync-manifest.tsv
```

The legacy `/downloads/client-sync-manifest.tsv` path remains only as a
compatibility fallback. The updater downloads only changed files, verifies
SHA256, removes stale managed files, and moves unmanaged local mod JARs aside.
It should fail closed: if sync fails, the manual launch helper should not open
Minecraft.

## Client Doctor

Installed path:

```text
~/Library/Application Support/Pummelchen/bin/pummelchen-client-doctor.sh
```

Manual helper:

```text
~/Applications/Pummelchen Send Logs.command
```

The doctor collects logs, crash reports, Pummelchen updater state, and file
hashes, redacts local paths and common token patterns, zips the bundle, and
uploads it to the VPS.

## Client Troubleshooting Commands

Check manifest:

```bash
~/Library/Application\ Support/Pummelchen/bin/pummelchen-auto-update.sh --check-only
```

Force sync:

```bash
~/Library/Application\ Support/Pummelchen/bin/pummelchen-auto-update.sh
```

Upload diagnostics:

```bash
~/Library/Application\ Support/Pummelchen/bin/pummelchen-client-doctor.sh --upload
```

Run the real local client launch smoke after any client-package change:

```bash
cd /path/to/MinecraftServer
python3 scripts/check_client_mod_dependencies.py "$HOME/Library/Application Support/minecraft/mods" --minecraft-version 26.1.2 --neoforge-version 26.1.2.71
python3 scripts/sanitize_resource_pack_metadata.py "$HOME/Library/Application Support/minecraft" --write
python3 scripts/macos_client_launch_smoke.py --timeout 600
```

The smoke test opens the local NeoForge client with launcher-derived arguments,
watches `latest.log` and new crash reports, and exits once the client reaches a
startup marker such as `Sound engine started`.
