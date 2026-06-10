# Mod Acceptance Lab

> **Purpose**: Test mod compatibility in isolated throwaway servers before any jar reaches the live production server. This is the system's primary safety mechanism — it prevents broken mods from crashing the 243-mod production pack.

## Why Isolated Testing

A 243-mod pack has complex interaction surfaces. Adding one mod can fail in ways that are invisible until the server tries to load all mods together. The acceptance lab creates disposable NeoForge server instances on non-live ports, tests candidates in isolation, and only promotes mods that pass multiple test stages.

## Testing Stages (in order)

```
Stage 1: Isolated Candidate Test
  → Candidate jar + dependency closure + 9 known-good random mods
  → Throwaway server on non-live port
  → Boot to "Done" or fail
  WHY: Keeps candidate as likely failure source while catching interaction bugs

Stage 2: Full-Pack Boot Test
  → All 243 active mods + candidate
  → Temporary server instance
  → Boot to "Done" or fail
  WHY: Catches conflicts that only appear with the full mod set

Stage 3: Pyramid Rollups (for full-pack acceptance)
  → 10-mod blocks at level 0
  → Adjacent passing blocks merged and retested upward
  → Until one passing block remains (recorded as YYYY-MM-DD_Vn)
  WHY: Proves the entire pack can boot together, not just individual mods

Stage 4: Headless Client Join
  → Real Minecraft Java client under Xvfb
  → Quick-play join to isolated server
  → Walk, idle 360s, capture evidence
  WHY: Catches client-only crashes (NoClassDefFoundError, shader compile failures)

Stage 5: Gameplay/Load Lab
  → Fresh world idle, chunk generation, manual join windows
  WHY: Validates gameplay stability beyond "server starts"
```

## The 10-Mod Candidate Rule

Every new or updated mod is tested with:
- The candidate jar itself
- Its required dependency closure (from NeoForge TOML, JarJar, bytecode hints, datapack namespaces)
- 9 deterministic random active mods that have passing history

This keeps the candidate as the likely failure source while providing enough context to catch interaction bugs early.

```bash
python3 scripts/mod_acceptance_lab.py \
  --db data/minecraft_mods.sqlite \
  --server-dir /var/minecraft_26.1.2 \
  run-files --include-active-deps /path/to/candidate.jar
```

## Dependency Scanning

**Why it matters**: Simple filename matching misses embedded dependencies. The scanner handles:
- NeoForge TOML metadata (required mods, version ranges)
- Embedded JarJar libraries (e.g., Productive Farming bundles `productivelib`)
- Static bytecode/JSON hints
- Datapack provider namespaces (e.g., Gamingbarn gun extensions need the `gbg` namespace)

`run-block-client` revalidates dependency closure before starting Java, so synthetic blocks fail fast when a required provider was removed.

## Pyramid Releases

Full active-pack acceptance uses a pyramid structure:

```
Level 0: [Block 1: mods 1-10] [Block 2: mods 11-20] ... [Block N]
Level 1: [Merged 1+2] [Merged 3+4] ...
Level 2: [Merged (1+2)+(3+4)] ...
...
Top:     [Single passing block = all mods verified together]
```

```bash
python3 scripts/mod_acceptance_lab.py run-pyramid --release-key YYYY-MM-DD_V1
```

Results stored in: `mod_acceptance_releases`, `mod_acceptance_blocks`, `mod_acceptance_runs`, `mod_acceptance_items`.

## Headless Block Client Tests

After server-side blocks pass, test matching client-side blocks with a real client:

```bash
python3 scripts/headless_client_lab.py setup
python3 scripts/mod_acceptance_lab.py run-block-client --release-key YYYY-MM-DD_V1 --level 0 --ordinal 1
python3 scripts/mod_acceptance_lab.py run-block-clients --release-key YYYY-MM-DD_V1 --level 0 --limit 3
```

**Technical details**:
- HeadlessMC/HMC-Specifics under Xvfb (or GPU-backed display for shader validation)
- Legacy `hmc-specifics-2.4.0.jar` cached for HeadlessMC 2.9.0 compatibility
- Client-side `NoClassDefFoundError` and `ClassNotFoundException` are **fatal** harness errors
- Offline mode default for isolated tests; Realms auth noise ignored

## Handling Failed Mods

Failed mods stay out of the live server. Failed work directories are preserved for log analysis.

**If a repair is fully understood**, register a fixed jar as a linked duplicate:

```bash
python3 scripts/mod_acceptance_lab.py register-fixed \
  --original-mod-id 123 \
  --fixed-jar /var/minecraft_mods/codex-fixed/example.jar \
  --patch-notes "Short explanation of the repair"
```

The original remains traceable; the fixed copy gets its own checksum, patch notes, and promotion status.

**Known repair scripts**:
- `patch_gbg_enchantments.py` — Gamingbarn gun datapack schema repair
- `patch_mots_structures_lang.py` — MOTS Structures 1.4 English JSON fix
- `patch_pack_mcmeta_compat.py` — Pack metadata compatibility repair
- `patch_productivefarming_bucket_model.py` — Bucket item model JSON fix

Only promote a patched jar after both an isolated `run-files` server test and a matching headless client block test pass.

## Current Production Proof

The V1D pyramid promotion (`release_20260606_V1D_pyramid`) passed:
- Isolated server boot with 243 promoted jars
- HeadlessMC/HMC-Specifics client startup under Xvfb
- Quick-play join + 360 seconds in-game idle
- Client package dependency parity
- Live server boot to `Done`

**Failed candidates removed during V1→V1D progression**:
- V1: Immersive Vehicles/MTS, Bloom, Maple, Stoneholm
- V1A: Alex's Mobs NeoForge, Berezka API, EDM, Epic Structures Villages
- V1B: `abandoned_structures` (required excluded `berezka_api`)
- V1C→V1D: DreamDisplays (client-side `NoClassDefFoundError`)
