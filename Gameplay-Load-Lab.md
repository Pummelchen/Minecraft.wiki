# Gameplay Load Lab

The load lab moves validation beyond "the server starts" into repeatable
scenario measurements.

## Commands

```bash
cd /var/minecraft_mods
python3 scripts/gameplay_load_lab.py scenarios
python3 scripts/gameplay_load_lab.py run fresh_world_idle --remove-lab-world
python3 scripts/gameplay_load_lab.py run chunk_spiral --remove-lab-world
python3 scripts/gameplay_load_lab.py run manual_join_window --duration 900
```

`--dry-run` is used by CI and deployment validation:

```bash
python3 scripts/gameplay_load_lab.py run fresh_world_idle --dry-run
```

## Storage

Results are stored in SQLite:

- `load_lab_runs`
- `load_lab_samples`

## Safety

Real scenarios:

- use a temporary `level-name`,
- back up and restore `server.properties`,
- stop the test server cleanly,
- optionally remove the lab world with `--remove-lab-world`.

## Current Limits

The lab does not yet simulate 100 real protocol clients. Use
`manual_join_window` for real-client test sessions until a protocol-compatible
bot framework is selected.
