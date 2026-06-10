# Deployment and Releases

> **Core concept**: Every deployable state is captured as an immutable release. Deployments switch pointers between releases. Rollback is atomic — point back to a previous release and restart.

## Why Immutable Releases

Mod packs are fragile. A release captures the exact tested state (server files, client manifest, DB snapshot, checksums). If a new release causes problems, rollback restores the previous known-good state without reconstructing it from parts. Releases are never mutated after creation.

## Release Artifacts

Each release under `/var/minecraft_mods/releases/<release-id>/` contains:

| Artifact | Purpose |
|---|---|
| `server-files/` | Exact server mod/datapack files at time of release |
| `client-package/` | Client sync manifest and file references |
| `client-sync-manifest.tsv` | Per-file SHA256 manifest for client sync |
| `db-snapshot.sqlite` | Full SQLite backup at release time |
| `checksums.sha256` | Integrity verification |
| `release-metadata.json` | Release ID, status, creation timestamp |
| `changelog.md` | What changed since previous release |
| `*.zip`, `*.mrpack`, `*.dmg` | Built client artifacts (when present) |

Release ID format: `release_YYYYMMDD_VN_<label>` (e.g., `release_20260606_V1D_pyramid`). The `YYYY-MM-DD_VN` format is required for local backup ZIP eligibility.

## Deploy to VPS

```bash
# Validate locally, then deploy
bash scripts/validate_project.sh
bash scripts/deploy_project.sh --host root@91.99.176.243

# Deploy and create a release from current state
bash scripts/deploy_project.sh --host root@91.99.176.243 --create-release
```

**What deploy does**: Runs local quality gate → rsyncs project files → installs/reloads systemd services → installs Nginx/Prometheus/Grafana config → installs alert rules → repairs resource-pack metadata → rebuilds client package if needed → validates client dependencies → regenerates status site → smoke-tests HTTP and metrics → checks SQLite integrity.

**Fresh VPS bootstrap** (explicit, not part of normal deploy):
```bash
sudo bash scripts/provision_vps_packages.sh --dry-run
sudo bash scripts/provision_vps_packages.sh --include-grafana
```

## Daily Release Pipeline

The cron at 12:00 UTC runs the full pipeline automatically:

```
cron → run_daily_release_pipeline.sh → daily_release_pipeline.py
```

Pipeline stages:
1. **Scan**: Check up to 40 tracker rows for compatible new releases
2. **Test**: Apply up to 5 candidates through isolated acceptance + full-pack boot
3. **Acceptance**: Run 10-mod pyramid chain on staging server snapshot
4. **Headless**: Top accepted block through headless client join test
5. **Package**: Rebuild and validate client package in isolation
6. **Release**: Create immutable release from staging snapshot
7. **Deploy**: Activate release on live server
8. **Cleanup**: Prune old releases, remove stale artifacts, backup ZIPs

**Safety**: The pipeline uses `/var/minecraft_mods/.pipeline_staging` as a staging area. Live server files are not mutated until the deploy step. If any late step fails, rollback to the previous active release is automatic.

## Release Management Commands

```bash
# List all releases
python3 scripts/release_manager.py list

# Validate a specific release
python3 scripts/release_manager.py validate <release-id>

# Show current release JSON
python3 scripts/release_manager.py current-json

# Prune old releases (keep active + N rollback)
python3 scripts/release_manager.py prune --keep 2

# Cleanup artifacts (dry run first)
python3 scripts/release_manager.py cleanup --dry-run
python3 scripts/release_manager.py cleanup --include-headless-cache
```

## Rollback

**Why explicit DB restore**: DB restore is a separate flag so operational logs (update events, test runs) created after the release are not silently lost.

```bash
# Rollback to previous release
python3 scripts/release_manager.py rollback
systemctl restart pummelchen-minecraft.service

# Rollback to specific release with DB restore
python3 scripts/release_manager.py rollback --release-id <release-id> --restore-db
systemctl restart pummelchen-minecraft.service
```

## Client Sync Protocol

```
Client resolves:  /downloads/current-release.json → { "release_id": "release_..." }
Client fetches:   /downloads/releases/<release-id>/client-sync-manifest.tsv
Client compares:  local file hashes vs manifest SHA256
Client downloads: only changed files from /downloads/releases/<release-id>/client-files/
Client verifies:  SHA256 per file before installation
```

The legacy `/downloads/client-sync-manifest.tsv` path is a compatibility fallback.

## Local Mac Release Backups

Flat ZIP backups in the source checkout's `Backup/` directory (gitignored):

```bash
python3 scripts/backup_releases_local.py \
  --remote root@91.99.176.243 \
  --ssh-control-path /tmp/codex-mc-root-91.99.176.243-22 \
  --release-root /var/minecraft_mods/releases \
  --output-dir Backup
```

Output: `Server_26.1.2_<label>.zip`, `Client_26.1.2_<label>.zip`. The VPS daily pipeline also creates these under `/var/minecraft_mods/release_backups`.

## Pre-Release Validation

Before creating a release, the package must pass:

```bash
# Repair known schema drift
python3 scripts/sanitize_resource_pack_metadata.py /var/minecraft_26.1.2/client-package --write

# Rebuild client package
python3 scripts/daily_update.py --db data/minecraft_mods.sqlite --server-dir /var/minecraft_26.1.2 rebuild-client

# Validate client dependencies
python3 scripts/check_client_mod_dependencies.py /var/minecraft_26.1.2/client-package --minecraft-version 26.1.2 --neoforge-version 26.1.2.71

# Real macOS client smoke (on Mac with Minecraft installed)
python3 scripts/macos_client_launch_smoke.py --timeout 600
```
