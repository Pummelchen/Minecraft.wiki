# Client Setup Guide

A step-by-step guide to install the Pummelchen Minecraft client on your Mac. This gets you the exact same tested mod set as the server, with automatic updates every 5 minutes.

## Requirements

- Apple Silicon Mac (M1, M2, M3, M4)
- macOS 13 (Ventura) or newer
- Internet connection (~1 GB download on first install)
- Minecraft Java Edition installed

## Option A: DMG Installer (Recommended)

1. Download the installer:
   ```
   http://91.99.176.243:7788/downloads/Pummelchen-Client-Installer.dmg
   ```

2. Open the `.dmg` file

3. **First-time warning**: Since the DMG is unsigned (no Apple Developer account), macOS will block it. Right-click the app → **Open** → **Open** again.

4. The installer window appears with a progress bar. It will:
   - Download the current verified client package (~1 GB)
   - Install Java 25 (if not already present)
   - Install all mods, resource packs, and shader packs
   - Install the NeoForge 26.1.2 profile
   - Add the Pummelchen server to your server list
   - Install the background auto-updater
   - Open the Minecraft Launcher

5. In the launcher, select the **NeoForge 26.1.2** profile and click Play.

6. Join server: **91.99.176.243:25565**

## Option B: Standalone Auto-Updater

If you already have NeoForge installed and just want the mod sync + auto-updates:

```bash
curl -fsSL http://91.99.176.243:7788/downloads/install-updater.command -o ~/Downloads/install-updater.command && bash ~/Downloads/install-updater.command
```

This downloads the updater script from the server, installs the `launchd` background agent, and runs the first sync immediately.

## How Auto-Updates Work

After installation, a background service checks the server every 5 minutes for new releases:

- **When Minecraft is closed**: Downloads only changed/new files, verifies each with SHA256, removes deleted mods. Takes seconds for small updates.
- **When Minecraft is running**: Skips the sync to avoid file conflicts. Will update on the next cycle after you close the game.
- **macOS notification**: You'll see a banner when an update is applied.

You don't need to do anything — just close Minecraft occasionally and updates happen automatically.

## Manual Update Commands

Force an immediate sync (useful after server updates or if something seems off):

```bash
bash "$HOME/Library/Application Support/Pummelchen/pummelchen-updater.sh" --force
```

Preview what would change without downloading anything:

```bash
bash "$HOME/Library/Application Support/Pummelchen/pummelchen-updater.sh" --dry-run
```

Reinstall the updater script itself (if you need the latest version):

```bash
curl -fsSL http://91.99.176.243:7788/downloads/pummelchen-updater.sh \
  -o "$HOME/Library/Application Support/Pummelchen/pummelchen-updater.sh" && \
chmod +x "$HOME/Library/Application Support/Pummelchen/pummelchen-updater.sh" && \
bash "$HOME/Library/Application Support/Pummelchen/pummelchen-updater.sh" --force
```

## Viewing Logs

```bash
# Live log output (follow in real-time)
tail -f "$HOME/Library/Logs/Pummelchen/updater.log"

# Last 50 lines
tail -50 "$HOME/Library/Logs/Pummelchen/updater.log"
```

## Troubleshooting

**Client won't start / mod error**
```bash
# Force a full re-sync from server
bash "$HOME/Library/Application Support/Pummelchen/pummelchen-updater.sh" --force
```

**Auto-updater not running**
```bash
# Check if the service is loaded
launchctl list | grep pummelchen

# Restart it
launchctl bootout gui/$(id -u)/com.pummelchen.updater 2>/dev/null
launchctl bootstrap gui/$(id -u) "$HOME/Library/Agents/com.pummelchen.updater.plist"
```

**Want to use a different Minecraft directory**
```bash
export MINECRAFT_DIR="/path/to/your/minecraft"
bash "$HOME/Library/Application Support/Pummelchen/pummelchen-updater.sh" --force
```

## Uninstall

```bash
# Stop the auto-updater
launchctl bootout gui/$(id -u)/com.pummelchen.updater

# Remove updater files
rm -f "$HOME/Library/Agents/com.pummelchen.updater.plist"
rm -f "$HOME/Library/Application Support/Pummelchen/pummelchen-updater.sh"
rm -rf "$HOME/Library/Application Support/Pummelchen"
rm -rf "$HOME/Library/Logs/Pummelchen"

# Remove synced state (mods stay in place)
rm -rf "$HOME/Library/Application Support/minecraft/.pummelchen"
```

Note: This does **not** remove the mods from your Minecraft folder — only the updater infrastructure. Your mods, resource packs, and shader packs stay as-is.
