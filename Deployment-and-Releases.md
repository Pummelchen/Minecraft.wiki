# Deployment and Releases

## Source Repository

Source repo:

```text
https://github.com/Pummelchen/MinecraftServer
```

The GitHub repository tracks source code, docs, configs, monitoring files, URL
batch inputs, and lightweight CSV exports. It intentionally excludes:

- Runtime upload tokens.
- Live SQLite databases.
- SQLite backups.
- Built ZIP, MRPack, and DMG packages.
- Generated `site/public` output.
- Logs and Python bytecode.

## Deploy Source Changes To VPS

From a local checkout:

```bash
bash scripts/validate_project.sh
bash scripts/deploy_project.sh --host root@91.99.176.243
```

To create a new immutable release from the current server/client files during
deploy:

```bash
bash scripts/deploy_project.sh --host root@91.99.176.243 --create-release
```

The deploy script validates locally, syncs project-owned files, installs
systemd/Nginx/Prometheus/Grafana config, runs the VPS validation gate,
regenerates the public site, smoke-tests HTTP and metrics, and checks SQLite
integrity.

## Release Discipline

Current release artifacts are generated from `/var/minecraft_26.1.2/client-package`:

- `minecraft_26.1.2_client_macos_apple_silicon.zip`
- `minecraft_26.1.2_client_macos_apple_silicon.zip.sha256`
- `pummelchen-server-26.1.2.mrpack`
- `Pummelchen-Client-Installer.dmg`

Immutable releases are managed by:

```bash
python3 /var/minecraft_mods/scripts/release_manager.py list
python3 /var/minecraft_mods/scripts/release_manager.py validate <release-id>
python3 /var/minecraft_mods/scripts/release_manager.py current-json
```

Each release stores:

- release ID and status,
- server files and datapacks,
- client package manifest,
- ZIP/MRPack/DMG artifacts when present,
- checksums,
- DB snapshot,
- changelog and metadata,
- public client sync manifest under `/downloads/releases/<release-id>/`.

Clients resolve `/downloads/current-release.json` and then sync from the
release-specific manifest. The old `/downloads/client-sync-manifest.tsv` path is
only a compatibility fallback.

## Rollback

Rollback to the previous active release:

```bash
python3 /var/minecraft_mods/scripts/release_manager.py rollback
systemctl restart pummelchen-minecraft.service
```

Rollback to a specific release and restore the DB snapshot:

```bash
python3 /var/minecraft_mods/scripts/release_manager.py rollback --release-id <release-id> --restore-db
systemctl restart pummelchen-minecraft.service
```

DB restore is explicit so operational logs created after the release are not
silently removed.
