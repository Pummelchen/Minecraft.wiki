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
PYTHON_BIN=/Users/andreborchert/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/bin/python3 bash scripts/validate_project.sh
bash scripts/deploy_project.sh --host root@91.99.176.243
```

Fresh VPS package bootstrap is explicit and separate from normal deploy:

```bash
sudo bash scripts/provision_vps_packages.sh --dry-run
sudo bash scripts/provision_vps_packages.sh --include-grafana
```

To create a new immutable release from the current server/client files during
deploy:

```bash
bash scripts/deploy_project.sh --host root@91.99.176.243 --create-release
```

The deploy script validates locally, syncs project-owned files, installs
systemd/Nginx/Prometheus/Grafana config and Prometheus alert rules, runs the VPS
validation gate, repairs client package resource-pack metadata, rebuilds the
client package when that repair changes files, validates required client mod
dependencies, regenerates the public site, smoke-tests HTTP and metrics, and
checks SQLite integrity.

## Release Discipline

Current release artifacts are generated from `/var/minecraft_26.1.2/client-package`:

- `minecraft_26.1.2_client_macos_apple_silicon.zip`
- `minecraft_26.1.2_client_macos_apple_silicon.zip.sha256`
- `pummelchen-server-26.1.2.mrpack`
- `Pummelchen-Client-Installer.dmg`

Before creating a release, the package must pass:

```bash
cd /var/minecraft_mods
python3 scripts/sanitize_resource_pack_metadata.py /var/minecraft_26.1.2/client-package --write
python3 scripts/daily_update.py --db data/minecraft_mods.sqlite --server-dir /var/minecraft_26.1.2 rebuild-client
python3 scripts/check_client_mod_dependencies.py /var/minecraft_26.1.2/client-package --minecraft-version 26.1.2 --neoforge-version 26.1.2.71
```

After syncing a Mac test client to the release, run:

```bash
python3 scripts/macos_client_launch_smoke.py --timeout 600
```

Do not mark a release as tested for clients if the real macOS smoke fails.

Immutable releases are managed by:

```bash
python3 /var/minecraft_mods/scripts/release_manager.py list
python3 /var/minecraft_mods/scripts/release_manager.py validate <release-id>
python3 /var/minecraft_mods/scripts/release_manager.py current-json
python3 /var/minecraft_mods/scripts/release_manager.py prune --keep 2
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

The daily noon UTC updater is a full release pipeline. Cron runs
`scripts/run_daily_release_pipeline.sh`, which calls
`scripts/daily_release_pipeline.py`. The pipeline scans and applies compatible
updates with release creation disabled, runs the 10-mod pyramid server
acceptance chain, runs the top accepted block through the headless client join
test, rebuilds and validates the client package, creates and activates the
release, regenerates the website, runs cleanup, and writes flat release backup
ZIPs under `/var/minecraft_mods/release_backups`. If acceptance or packaging
fails after an update is applied, it rolls the live files and DB back to the
previous active immutable release.

Newly generated release IDs use the `release_YYYYMMDD_VN_<label>` style. This
keeps normal daily/deploy releases eligible for flat ZIP backup names without
creating timestamp-named ZIPs.

Release pruning keeps the active release plus the requested number of inactive
rollback releases. It removes older generated release directories and public
download links, then records a `prune` event in SQLite. Run it after heavy
test/debug cycles because each full client ZIP plus MRPack release is large.

The broader cleanup command also removes old diagnostic ZIP uploads, stale
partial upload files, empty upload directories, test logs, rollback snapshots,
and recreatable HeadlessMC caches:

```bash
python3 /var/minecraft_mods/scripts/release_manager.py cleanup --dry-run
python3 /var/minecraft_mods/scripts/release_manager.py cleanup --include-headless-cache
```

## Local Mac Release Backups

Local release backups are kept outside git as flat ZIP files under the source
checkout's ignored `Backup/` directory. Each release produces:

- `Server_26.1.2_<release-label>.zip`
- `Client_26.1.2_<release-label>.zip`

From the Mac checkout:

```bash
python3 scripts/backup_releases_local.py \
  --remote root@91.99.176.243 \
  --ssh-control-path /tmp/codex-mc-root-91.99.176.243-22 \
  --release-root /var/minecraft_mods/releases \
  --output-dir Backup
```

The current promoted release backs up as
`Backup/Server_26.1.2_2026-06-06_V1.zip` and
`Backup/Client_26.1.2_2026-06-06_V1.zip`. Timestamped deploy release IDs are skipped
by default; local backup ZIPs are reserved for version-style labels such as
`YYYY-MM-DD_V1`. The VPS daily pipeline automatically creates the same flat ZIP
pair under `/var/minecraft_mods/release_backups`. Deploys run with
`--create-release` additionally pull those ZIPs into local `Backup/` after the
VPS release is created and activated.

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
