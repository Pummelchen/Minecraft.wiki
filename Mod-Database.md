# Mod Database

> **Purpose**: SQLite database that tracks every mod's lifecycle — from initial URL import through acceptance testing to production deployment and performance profiling. It is the single source of truth for the entire system.

## Location

```
/var/minecraft_mods/data/minecraft_mods.sqlite
```

**Why SQLite**: Single-operator, single-VPS system. No concurrent writers from multiple hosts. SQLite provides transactional consistency between mod state, test results, and release metadata without the operational overhead of a server database.

## Key Tables

| Table | Purpose | When it's written |
|---|---|---|
| `mods` | Canonical mod rows with status, names, URLs | Import, acceptance, update |
| `source_urls` | CurseForge, Modrinth, NeoForge source URLs per mod | Import, metadata resolution |
| `mod_files` | Selected files, `installed_on_server`, `included_in_client` flags | Acceptance, sync, install |
| `test_runs` | Boot test history (pass/fail, log excerpts) | Every acceptance/full-pack test |
| `server_instances` | Versioned server folders (multi-version support) | Migration, sync |
| `mod_server_files` | Selected file per server instance | Install, rollback |
| `mod_metadata` | Group tags, side, summaries, risk flags, dependency notes | Backfill, manual edit |
| `mod_notes` | Free-text notes per mod (failure reasons, context) | Acceptance failures, repairs |
| `update_runs` | Daily/manual update run metadata | Every update pipeline run |
| `update_events` | Individual accepted/failed update events | Update pipeline |
| `backup_snapshots` | Pre-update DB and manifest snapshots | Before every update |
| `release_metadata` | Immutable release records | Release creation/activation |
| `client_log_uploads` | Diagnostic bundle upload index | Client Doctor uploads |
| `client_installer_sessions` | DMG installer session tracking | Client installs |
| `client_installer_events` | Installer step-by-step events | During install |
| `performance_runs` | Baseline and comparison profiling runs | Profiling pipeline |
| `mod_performance_profiles` | Remove-one RAM/CPU deltas per mod | Profiling pipeline |
| `mod_risk_scores` | Computed risk scores per mod | Risk scoring |
| `profiling_queue` | Priority queue for performance profiling | Risk scoring |
| `headless_client_runs` | Headless client test results | Headless lab runs |
| `mod_acceptance_runs` | Individual acceptance test runs | Acceptance lab |
| `mod_acceptance_items` | Items within acceptance runs | Acceptance lab |
| `mod_acceptance_releases` | Pyramid release records | Pyramid rollups |
| `mod_acceptance_blocks` | Blocks within pyramid releases | Pyramid rollups |
| `load_lab_runs` | Gameplay load lab run records | Load lab scenarios |
| `load_lab_samples` | Time-series samples within runs | Load lab scenarios |

## Status Taxonomy

`mods.active_status` is the top-level enum. Detailed reasons go in `mods.server_status`, `mods.client_package`, and `mod_notes`.

| Status | Meaning | Action required |
|---|---|---|
| `ok` | Accepted and deployed | None — monitor |
| `failed` | Tested and rejected | Investigate in isolated lab |
| `codex_fixed_candidate` | AI-repaired duplicate exists | Promote or reject |
| `awaiting_compatible_release` | Valid project, no 26.1.x file | Wait, daily pipeline rechecks |
| `blocked_by_dependency` | Dependency missing/incompatible | Resolve dependency first |
| `reference_only` | Context only, not deployable | None |
| `source_unresolved` | URL could not be resolved | Find correct URL |
| `duplicate` | Collapsed into canonical row | None |
| `pending` | Imported, not processed | Run acceptance |
| `unknown` | Unclassified | Review and classify |

## Useful Queries

```bash
# Database summary (mod counts by status)
python3 scripts/moddb.py --db data/minecraft_mods.sqlite summary

# Normalize legacy status values
python3 scripts/moddb.py --db data/minecraft_mods.sqlite normalize-statuses

# All failed mods with reasons
python3 scripts/moddb.py --db data/minecraft_mods.sqlite sql \
  "SELECT name, server_status, primary_url FROM mods WHERE duplicate_of_id IS NULL AND active_status='failed' ORDER BY lower(name)"

# Recent visible update events
sqlite3 data/minecraft_mods.sqlite \
  "SELECT tested_at, event_type, status, new_file_name FROM update_events WHERE visible_on_site=1 ORDER BY tested_at DESC LIMIT 20;"

# Recent installer sessions
sqlite3 data/minecraft_mods.sqlite \
  "SELECT first_seen_at, completed_at, status, release_id FROM client_installer_sessions ORDER BY first_seen_at DESC LIMIT 20;"
```

## Install-State Reconciliation

**When to use**: SQLite says a jar is installed but the live server and client manifest no longer contain it. This happens after manual file changes or incomplete rollbacks.

**Why targeted sync, not global**: Some tracker rows intentionally store combined dependency files (e.g., `mod.jar + dependency.jar`), so a global exact filename sync can clear good rows.

```bash
python3 scripts/sync_mod_install_state.py \
  --db /var/minecraft_mods/data/minecraft_mods.sqlite \
  --server-dir /var/minecraft_26.1.2 \
  --client-manifest /var/minecraft_mods/site/public/downloads/releases/<release-id>/client-sync-manifest.tsv \
  --filter-regex 'pattern_to_match' \
  --apply
```

## Importing URL Batches

Mods enter the system through URL batch imports:

```bash
# Import URLs into queue
python3 scripts/import_url_batch.py /path/to/urls.txt \
  --db data/minecraft_mods.sqlite \
  --batch-name 20260604-new-batch

# Process batch (download, test, install)
python3 scripts/process_url_batch.py \
  --db data/minecraft_mods.sqlite \
  --batch-name 20260604-new-batch \
  --limit 5
```

Supported sources: CurseForge project URLs, Modrinth project URLs. The processor handles version selection, dependency resolution, and acceptance testing automatically.
