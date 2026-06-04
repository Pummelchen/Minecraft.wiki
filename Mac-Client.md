# Mac Client

Target clients are macOS Apple Silicon M2/M3+ machines.

## Install Path

Users download the DMG from:

```text
http://91.99.176.243:7788/downloads/Pummelchen-Client-Installer.dmg
```

The DMG app downloads the current verified client ZIP from the VPS, verifies
SHA256, runs `client-package/Install Mods.command`, and opens Minecraft when the
client is ready.

## Installer Responsibilities

- Verify Apple Silicon architecture.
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

The updater reads:

```text
http://91.99.176.243:7788/downloads/client-sync-manifest.tsv
```

It downloads only changed files, verifies SHA256, removes stale managed files,
and moves unmanaged local mod JARs aside. It should fail closed: if sync fails,
the manual launch helper should not open Minecraft.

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
