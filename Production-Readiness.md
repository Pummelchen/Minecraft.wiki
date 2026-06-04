# Production Readiness

The control plane is useful and hardened, but Minecraft gameplay at 100 clients
needs stronger runtime proof than boot tests.

## What Is Good

- SQLite source of truth.
- One-mod-at-a-time update testing.
- Rollback behavior for failed boot tests and package rebuild failures.
- Client package SHA256 validation.
- Per-file client auto-update.
- Mac Client Doctor log upload path.
- Public status/install site.
- Hardened nginx and systemd service boundaries.
- Git repository with secrets ignored.

## What Is Not Good Yet

- Boot tests prove startup, not gameplay stability.
- No immutable release model yet.
- No staged/canary client rollout channel.
- Limited Minecraft-level telemetry.
- No automated load lab for 100-client scenarios.
- Client upload token is shared across clients.
- Mac DMG is ad-hoc signed, not notarized.

## Five Highest-Impact Improvements

1. Immutable releases with rollback.
   - Release ID, DB snapshot, server manifest, client manifest, checksums,
     changelog, and test proof.
   - Clients pin to release ID.
   - One-command rollback.

2. Real Minecraft observability.
   - TPS/MSPT, heap, GC pauses, player count, chunk generation, world saves,
     network, crash rate.
   - Grafana operator dashboard plus simplified public summary.

3. Staged client rollouts.
   - `canary`, `stable`, and `rollback` channels.
   - Promote only after a clean canary window.

4. CI/CD.
   - Python compile, shell syntax, manifest parity, nginx syntax, site
     generation, secret checks, package rebuild smoke test.
   - Deploy script that validates and records the release.

5. Gameplay load lab.
   - Simulate joins, chunk exploration, idle, worldgen-heavy movement, and
     restarts.
   - Compare TPS/RAM/CPU/GC per scenario and per mod group.

## Go-Live Gate For 100 Clients

Before a large event:

- Full backup exists and restore has been tested.
- Server/client parity check is clean.
- Client canary users updated successfully.
- At least one realistic gameplay test completed.
- TPS/MSPT and heap are being monitored.
- Client Doctor upload path is confirmed.
- Rollback plan is written and rehearsed.
