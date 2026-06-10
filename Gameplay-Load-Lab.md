# Gameplay Load Lab

> **Purpose**: Validate gameplay stability beyond "the server starts." Boot tests prove the JVM loads all mods; the load lab proves the game actually works under controlled scenarios.

## Why This Exists

A server can boot to `Done` and still be unplayable — chunk generation crashes, world-generation deadlocks, or mod interactions that only trigger during gameplay. The load lab provides repeatable scenario measurements to catch these issues.

## Available Scenarios

| Scenario | What it tests | When to use |
|---|---|---|
| `fresh_world_idle` | New world creation + idle stability | After major mod changes |
| `chunk_spiral` | Chunk generation under exploration load | After adding worldgen mods |
| `manual_join_window` | Real player join within time window | Before play sessions |

## Commands

```bash
# List available scenarios
python3 scripts/gameplay_load_lab.py scenarios

# Run a scenario (removes lab world after)
python3 scripts/gameplay_load_lab.py run fresh_world_idle --remove-lab-world
python3 scripts/gameplay_load_lab.py run chunk_spiral --remove-lab-world
python3 scripts/gameplay_load_lab.py run manual_join_window --duration 900

# Dry run (CI/deploy validation — no actual server)
python3 scripts/gameplay_load_lab.py run fresh_world_idle --dry-run
```

## Storage

Results in SQLite tables `load_lab_runs` and `load_lab_samples`. Each run records timestamps, samples, and pass/fail status.

## Safety Design

Real scenarios:
- Use a temporary `level-name` (don't touch the live world)
- Back up and restore `server.properties`
- Stop the test server cleanly
- Optionally remove the lab world with `--remove-lab-world`

## Current Limitation

The lab does not yet simulate 100 real protocol clients. Use `manual_join_window` for real-client test sessions. A protocol-compatible bot framework would enable automated multi-client load testing.
