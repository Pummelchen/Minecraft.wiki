# Mod Acceptance Lab

The mod acceptance lab tests compatibility before a jar reaches the live
Pummelchen server. It creates throwaway NeoForge server directories under
`/var/minecraft_mods/mod_acceptance_lab`, uses non-live ports, and removes lab
work directories by default.

## Candidate Rule

Every new or newly compatible mod is tested as:

- the candidate jar,
- required dependency closure from NeoForge metadata and static hints,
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
