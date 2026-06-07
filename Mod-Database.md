# Mod Database

SQLite is the source of truth for current mod status.

Production DB:

```text
/var/minecraft_mods/data/minecraft_mods.sqlite
```

## Important Tables

- `mods`: canonical mod rows and compatibility status.
- `source_urls`: CurseForge, Modrinth, NeoForge, or other source URLs.
- `mod_files`: selected files and whether they are installed server-side or
  included client-side.
- `test_runs`: boot test history.
- `server_instances`: versioned server folders.
- `mod_server_files`: selected files per server instance.
- `mod_metadata`: group tags, side, summaries, risk flags, dependency notes.
- `update_runs`: daily/manual update runs.
- `update_events`: accepted or failed update events.
- `backup_snapshots`: pre-update DB and manifest snapshots.
- `client_log_uploads`: Client Doctor upload index.
- `performance_runs`: baseline and comparison profile runs.
- `mod_performance_profiles`: remove-one performance deltas.

## Useful Queries

Summary:

```bash
python3 scripts/moddb.py --db data/minecraft_mods.sqlite summary
```

Normalize legacy or manually edited status rows:

```bash
python3 scripts/moddb.py --db data/minecraft_mods.sqlite normalize-statuses
```

## Top-Level Statuses

`mods.active_status` is intentionally compact. Detailed reasons stay in
`mods.server_status`, `mods.client_package`, and `mod_notes`.

- `ok` - accepted and usable in the project.
- `failed` - tested and rejected, crashed, or disabled.
- `codex_fixed_candidate` - Codex-repaired duplicate exists, but needs explicit
  final promotion or rejection.
- `awaiting_compatible_release` - valid project, no compatible
  NeoForge/Minecraft 26.1.x file yet.
- `blocked_by_dependency` - valid project, but a required dependency is missing
  or incompatible.
- `reference_only` - tracked for context, but not deployable as a server/client
  mod.
- `source_unresolved` - URL/project could not be resolved into a usable source.
- `duplicate` - duplicate tracker row collapsed into a canonical row.
- `pending` - imported or queued but not processed yet.
- `unknown` - genuinely unclassified data that needs review.

Failed canonical mods:

```bash
python3 scripts/moddb.py --db data/minecraft_mods.sqlite sql \
  "SELECT name, server_status, primary_url FROM mods WHERE duplicate_of_id IS NULL AND active_status='failed' ORDER BY lower(name)"
```

Visible update history:

```bash
sqlite3 data/minecraft_mods.sqlite \
  "SELECT tested_at, event_type, status, new_file_name FROM update_events WHERE visible_on_site=1 ORDER BY tested_at DESC LIMIT 20;"
```

## Install-State Reconciliation

If SQLite says a jar is installed but the live server and current client
manifest no longer contain that file, reconcile only the affected category
first. Some tracker rows intentionally store combined dependency descriptions
such as `mod.jar + dependency.jar`, so a global exact filename sync can
over-clear good rows.

Example for the stale Ultimate Plane / Immersive Vehicles / MTS category:

```bash
python3 /var/minecraft_mods/scripts/sync_mod_install_state.py \
  --db /var/minecraft_mods/data/minecraft_mods.sqlite \
  --server-dir /var/minecraft_26.1.2 \
  --client-manifest /var/minecraft_mods/site/public/downloads/releases/release_20260606_V1D_pyramid/client-sync-manifest.tsv \
  --filter-regex 'ultimate.*plane|plane-neoforge|immersive.*vehicle|minecraft-transport-simulator|transport-simulator|mts|oamp|new[_ -]?cars' \
  --apply
```

The command clears stale `mod_files.installed_on_server` and
`included_in_client` flags. If an `ok` mod has no active files left, it is
downgraded to `failed` with `client_package='Not included'` and a migration
note explaining the sync.

Client log upload index:

```bash
sqlite3 data/minecraft_mods.sqlite \
  "SELECT uploaded_at, client_id, crash_headline, stored_path FROM client_log_uploads ORDER BY uploaded_at DESC LIMIT 20;"
```

## Importing URL Batches

```bash
python3 scripts/import_url_batch.py /path/to/urls.txt \
  --db data/minecraft_mods.sqlite \
  --batch-name 20260604-new-batch
```

Process a batch:

```bash
python3 scripts/process_url_batch.py \
  --db data/minecraft_mods.sqlite \
  --batch-name 20260604-new-batch \
  --limit 5
```

Manual batch processing now rebuilds the client package after successful
non-metadata installs, so server and clients do not drift.
