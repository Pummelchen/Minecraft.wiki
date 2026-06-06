# Mod Acceptance Lab

The mod acceptance lab tests compatibility before a jar reaches the live
Pummelchen server. It creates throwaway NeoForge server directories under
`/var/minecraft_mods/mod_acceptance_lab`, uses non-live ports, and removes
successful lab work directories by default. Failed server/client work
directories are preserved for log and crash-report analysis.

## Current Production Proof

The current production acceptance result is `2026-06-06_V1D`, promoted as
immutable pack release `release_20260606_V1D_pyramid`.

- Server jars: 243.
- Client package: 242 mod jars, 9 resource packs, 1 shader pack.
- Final block: `256` /
  `CLIENT_PYRAMID_V1C_SANITIZED_NO_DREAMDISPLAYS`.
- Proof: isolated server boot, HeadlessMC/HMC-Specifics client startup under
  Xvfb, quick-play join, and 360 seconds of in-game idle.
- Live result: `/var/minecraft_26.1.2` booted to `Done` under
  `pummelchen-minecraft.service` after promotion.

Candidate history:

- `2026-06-06_V1` failed on severe data-pack/mod errors from Immersive
  Vehicles/MTS, Bloom, Maple, and underground_village/Stoneholm.
- `2026-06-06_V1A` failed on the next error layer: Alex's Mobs NeoForge,
  Berezka API, EDM, and Epic Structures Villages.
- `2026-06-06_V1B` failed because `abandoned_structures` required the excluded
  `berezka_api`.
- `2026-06-06_V1C` passed the server/client proof but was superseded because
  DreamDisplays produced a client-side `NoClassDefFoundError`.
- `2026-06-06_V1D` removed DreamDisplays and is the promoted release.

## Candidate Rule

Every new or newly compatible mod is tested as:

- the candidate jar,
- required dependency closure from NeoForge metadata, embedded JarJar
  libraries, static bytecode/JSON hints, and selected datapack provider
  namespaces,
- 9 deterministic random active mods that already have passing history.

This keeps the candidate as the likely failure source while still catching
interaction bugs early.

```bash
cd /var/minecraft_mods
python3 scripts/mod_acceptance_lab.py \
  --db data/minecraft_mods.sqlite \
  --server-dir /var/minecraft_26.1.2 \
  run-files --include-active-deps /path/to/candidate.jar
```

The daily/manual update pipeline uses the same 10-mod candidate rule before it
touches the live server or rebuilds client artifacts.

Dependency scanning intentionally covers cases that simple file-name matching
misses. Productive Farming bundles `productivelib` through NeoForge JarJar, and
Gamingbarn-style gun extensions reference the `gbg` namespace provided by the
base Gamingbarn's Guns jar.
`run-block-client` revalidates the selected block dependency closure before any
server boot, so synthetic exclusion candidates fail fast when a required
provider was removed.

## Pyramid Releases

Full active-pack acceptance starts with 10-mod blocks. Passing adjacent blocks
are merged and retested upward until a single block remains.

```bash
cd /var/minecraft_mods
python3 scripts/mod_acceptance_lab.py \
  --db data/minecraft_mods.sqlite \
  --server-dir /var/minecraft_26.1.2 \
  run-pyramid --release-key YYYY-MM-DD_V1
```

Results are stored in:

- `mod_acceptance_releases`
- `mod_acceptance_blocks`
- `mod_acceptance_runs`
- `mod_acceptance_items`

Use `systemctl status pummelchen-mod-acceptance-20260605-v1.service` and
`journalctl -u pummelchen-mod-acceptance-20260605-v1.service -f` for the
current background run.

## Headless Block Client Tests

After server-side blocks pass, test the matching client-side block with a real
HeadlessMC/HMC-Specifics client under Xvfb:

```bash
cd /var/minecraft_mods
python3 scripts/headless_client_lab.py setup
python3 scripts/mod_acceptance_lab.py \
  --db data/minecraft_mods.sqlite \
  --server-dir /var/minecraft_26.1.2 \
  run-block-client --release-key YYYY-MM-DD_V1 --level 0 --ordinal 1
```

`run-block-client` starts an isolated server for that accepted block, copies the
matching client mods into a per-run HeadlessMC game directory, joins through
quick-play, walks, and records server/HMC/Minecraft logs in SQLite table
`mod_acceptance_block_client_runs`. Use `run-block-clients` with `--limit` for a
small sequential batch. The command defaults to offline lab mode; use `--online`
only when testing against an authenticated account. Offline Realms auth noise is
ignored, but real multiplayer login failures remain fatal. Keep these tests
serial on the current VPS unless ffmpeg and the live server are idle.

The current HeadlessMC path seeds the HMC-Specifics cache with the legacy
`hmc-specifics-2.4.0.jar` runtime and removes stale game-folder
`hmc-specifics-*.jar` copies. This keeps HeadlessMC 2.9.0 compatible with the
26.1.2 specifics launch path. Client-side `NoClassDefFoundError` and
`ClassNotFoundException` are fatal harness errors.

## Failed Mods

Failed mods stay out of the live server. Investigate them one at a time in
isolated lab servers. If a small fix is fully understood, register the fixed jar
as a linked duplicate:

```bash
python3 scripts/mod_acceptance_lab.py \
  --db data/minecraft_mods.sqlite \
  register-fixed \
  --original-mod-id 123 \
  --fixed-jar /var/minecraft_mods/codex-fixed/example.jar \
  --patch-notes "Short explanation of the repair"
```

The original mod remains traceable, and the repaired copy is marked
`Codex_Fixed` with checksum, patch notes, file path, and promotion status.

For Gamingbarn-style gun datapack schema repairs, use:

```bash
python3 scripts/patch_gbg_enchantments.py broken.jar fixed.jar
```

For the known MOTS Structures 1.4 English language JSON defect, use:

```bash
python3 scripts/patch_mots_structures_lang.py broken.jar fixed.jar
```

Only promote the patched jar after an isolated `run-files` server test and a
matching headless client block test pass.
