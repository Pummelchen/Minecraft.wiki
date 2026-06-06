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
- Immutable release model with rollback, checksums, DB snapshots, and pinned
  client manifests.
- Prometheus/Grafana observability with project-owned alert rules.
- Gameplay/load lab plus pre-session network/release preflight.
- Validated deploy script and GitHub quality gate.
- Git repository with secrets ignored.

## What Is Not Good Yet

- Boot tests prove startup, not gameplay stability.
- No staged/canary client rollout channel.
- No protocol-compatible automated 100-client gameplay simulation yet.
- Client upload token is shared across clients.
- Mac DMG is unsigned and not notarized because the project has no Apple
  Developer account.

## Five Highest-Impact Improvements

1. Protocol-compatible gameplay load clients.
   - Simulate staged joins, chunk exploration, idle, reconnects, and restarts.
   - Compare TPS/RAM/CPU/GC per release and per mod group.

2. RCON/Spark TPS/MSPT with firewall hardening.
   - Keep RCON blocked from the public internet before enabling it.
   - Feed authoritative TPS/MSPT into Prometheus alerts.

3. Staged client rollouts.
   - `canary`, `stable`, and `rollback` channels.
   - Promote only after a clean canary window.

4. Per-client install identity.
   - Replace the shared upload token with revocable client identities.
   - Keep anonymous player-facing installs but make support uploads attributable.

5. Pregenerated event worlds.
   - Pregenerate worldgen-heavy areas before large sessions.
   - Keep rollback snapshots for event-ready worlds.

## Go-Live Gate For 100 Clients

Before a large event:

- Full backup exists and restore has been tested.
- Server/client parity check is clean.
- Client canary users updated successfully.
- At least one realistic gameplay test completed.
- TPS/MSPT and heap are being monitored, or TPS/MSPT are explicitly accepted as
  unavailable because RCON is still disabled for security.
- Client Doctor upload path is confirmed.
- Rollback plan is written and rehearsed.
