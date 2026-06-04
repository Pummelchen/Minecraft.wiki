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
ready.

## Installer Responsibilities

- Verify Apple Silicon architecture.
- Show visible progress and the log path.
- Resolve `/downloads/current-release.json`.
- Show planned mod/resource/shader counts.
- Download the about-1 GB client ZIP on first install.
- Install or reuse Java 25.
- Sync mods, resource packs, and shader packs.
- Install the NeoForge client profile.
- Add `Pummelchen Server` to `servers.dat`.
- Install the background LaunchAgent updater.
- Install `Pummelchen Minecraft.command`.
- Install `Pummelchen Send Logs.command`.
- Write state into `~/Library/Application Support/minecraft/.pummelchen`.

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
