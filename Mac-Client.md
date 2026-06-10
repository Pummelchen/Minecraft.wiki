# Mac Client

> **Target**: macOS Apple Silicon (M2/M3+) machines. The client distribution system ensures every player runs the exact same tested mod set as the server, with automatic updates and diagnostic feedback.

## Installation Flow

```
User downloads DMG → opens progress window → resolves active release
→ downloads ~1 GB client ZIP → verifies SHA256 → installs Java 25
→ syncs mods/resource packs/shader packs → installs NeoForge profile
→ adds server to servers.dat → installs background updater
→ opens Minecraft Launcher
```

**Download URL**: `http://91.99.176.243:7788/downloads/Pummelchen-Client-Installer.dmg`

**Why unsigned DMG**: No Apple Developer account. First launch requires macOS manual override (right-click → Open). The installer still verifies all downloaded packages by SHA256.

## DMG Installer Responsibilities

The DMG is intentionally small (~5 MB). It contains a Swift/AppKit progress window and a bootstrap script. The actual client package is downloaded from the VPS.

| Step | What happens | Telemetry event |
|---|---|---|
| App launch | Show progress window | `app_started` |
| Resolve release | Fetch `/downloads/current-release.json` | `release_resolved` |
| Show counts | Display planned mod/RP/SP counts | `counts_shown` |
| Download ZIP | Download and verify client package | `download_complete` |
| Install Java | Temurin 25 aarch64 (if not present) | `java_installed` |
| Sync files | Per-file manifest sync | `files_synced` |
| Install NeoForge | Client profile installation | `neoforge_installed` |
| Add server | Edit `servers.dat` for Pummelchen | `server_added` |
| Install updater | LaunchAgent + auto-update script | `updater_installed` |
| Open launcher | Launch Minecraft Launcher | `launcher_opened` |
| Complete | Record success in SQLite | `completed` |

Telemetry endpoint: `/client-logs/installer-event` (port 7788, proxied to 7791).

## Background Auto-Updater

| Property | Value |
|---|---|
| Installed path | `~/Library/Application Support/Pummelchen/bin/pummelchen-auto-update.sh` |
| Launch mechanism | macOS LaunchAgent |
| Update interval | Every 5 minutes (`auto_update_interval = 300` in config.toml) |
| Release pointer | `/downloads/current-release.json` |
| Sync manifest | `/downloads/releases/<release-id>/client-sync-manifest.tsv` |

**Behavior**: Downloads only changed files, verifies SHA256, removes stale managed files, moves unmanaged local mods aside. **Fails closed**: if sync fails, the launch helper does not open Minecraft.

**Troubleshooting**:
```bash
# Check manifest status
~/Library/Application\ Support/Pummelchen/bin/pummelchen-auto-update.sh --check-only

# Force sync
~/Library/Application\ Support/Pummelchen/bin/pummelchen-auto-update.sh
```

## Client Doctor

| Property | Value |
|---|---|
| Installed path | `~/Library/Application Support/Pummelchen/bin/pummelchen-client-doctor.sh` |
| Manual trigger | `~/Applications/Pummelchen Send Logs.command` |
| Upload endpoint | `/client-logs/upload` (POST, token-protected) |

**What it collects**: Crash reports, launcher logs, Pummelchen updater state, mod/resource/shader file hashes. All local paths and common token patterns are redacted before upload.

The background updater also runs the doctor in `--upload-if-new-crash` mode after each sync, so fresh crashes are uploaded automatically.

```bash
# Upload diagnostics
~/Library/Application\ Support/Pummelchen/bin/pummelchen-client-doctor.sh --upload
```

## Installed Launchers

| File | Purpose |
|---|---|
| `~/Applications/Pummelchen Minecraft.command` | Sync + open Minecraft |
| `~/Applications/Pummelchen Send Logs.command` | Run Client Doctor + upload |

## Client-Side Smoke Testing

After any client-package change, validate on a Mac with Minecraft installed:

```bash
python3 scripts/check_client_mod_dependencies.py "$HOME/Library/Application Support/minecraft/mods" --minecraft-version 26.1.2 --neoforge-version 26.1.2.71
python3 scripts/sanitize_resource_pack_metadata.py "$HOME/Library/Application Support/minecraft" --write
python3 scripts/macos_client_launch_smoke.py --timeout 600
```

**Why not in CI**: The smoke test opens the local Minecraft client, depends on installed launcher assets, native libraries, and Apple Silicon Java runtime — none of which exist in CI runners.
