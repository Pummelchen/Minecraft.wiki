# Production Readiness

> **Current state**: The control plane is functional and hardened for single-operator use. The main gap is proving gameplay stability under 100 concurrent clients — boot tests prove the server starts, not that it stays stable under load.

## What Works Well

| Capability | Status | Why it matters |
|---|---|---|
| SQLite source of truth | Production | Single consistent state for all operations |
| One-mod-at-a-time testing | Production | Isolates failure to the candidate mod |
| Automated rollback | Production | Failed updates restore previous state |
| Client SHA256 validation | Production | Tamper-proof client distribution |
| Per-file auto-update | Production | Efficient updates without full re-download |
| Client Doctor uploads | Production | Remote diagnostics without screen sharing |
| Immutable releases | Production | Atomic deploy, instant rollback |
| Systemd service hardening | Production | Limited blast radius if a service is compromised |
| Prometheus alerts | Production | Proactive issue detection |
| CI quality gate | Production | Errors caught before reaching VPS |
| Secrets excluded from git | Production | No credential leakage |

## Known Gaps

| Gap | Impact | Mitigation |
|---|---|---|
| Boot tests ≠ gameplay stability | Server starts but may crash during play | Gameplay load lab (scenarios exist but limited) |
| No canary client rollout | All clients update simultaneously | Manual rollback available |
| No 100-client simulation | Cannot validate large-session readiness | `manual_join_window` scenario + preflight |
| Shared upload token | One compromised client = all clients affected | Acceptable for current scale |
| Unsigned DMG | macOS Gatekeeper blocks first launch | Manual override documented on status page |

## Highest-Impact Improvements (Priority Order)

### 1. Protocol-Compatible Load Clients
**Why**: Boot tests prove startup, not sustained gameplay. Simulated clients running chunk exploration, idle, reconnects, and restarts would compare TPS/RAM/CPU/GC across releases.
**Blocker**: No protocol-compatible bot framework selected yet.

### 2. RCON/Spark TPS/MSPT with Firewall
**Why**: Authoritative TPS/MSPT data enables precise performance regression detection and alerting. Currently falls back to log parsing which is less reliable.
**Prerequisite**: Port 25575 must be firewalled from public internet before enabling RCON.

### 3. Staged Client Rollouts
**Why**: All clients update simultaneously. A bad release affects everyone at once.
**Design**: `canary`, `stable`, `rollback` channels. Promote only after a clean canary window.

### 4. Per-Client Install Identity
**Why**: Shared upload token means one compromised client affects all. Revocable per-client identities would make support uploads attributable without losing anonymous install capability.

### 5. Pregenerated Event Worlds
**Why**: World generation is CPU-intensive. Pregenerating areas before large sessions prevents lag spikes during play.
**Includes**: Rollback snapshots for event-ready worlds.

## Go-Live Gate for 100 Clients

Before a large event, verify all of these:

- [ ] Full backup exists and restore has been tested
- [ ] Server/client parity check is clean (`comm` returns no output)
- [ ] At least one canary client updated successfully
- [ ] At least one realistic gameplay test completed (load lab scenario)
- [ ] TPS/MSPT monitoring active, or explicitly accepted as unavailable
- [ ] Client Doctor upload path confirmed working
- [ ] Rollback plan written and rehearsed
- [ ] Pre-session preflight passed (`load_preflight.py`)
