# Architecture

> **Design stage.** Nothing here is implemented.

## Operating model: one resident server

All three Minecraft ports stay open permanently, but they are held by a small TCP proxy rather than by the servers. This lets a server consume nothing at all while still appearing online to players.

### What a player experiences

1. The multiplayer list shows the server as **sleeping**, with a message such as "Connect to start — about 90 seconds".
2. Clicking Join returns a disconnect screen: "Starting 26.2 — rejoin in about 90 seconds." The proxy triggers the boot as it disconnects them.
3. The second attempt connects to a fully loaded server. The proxy forwards traffic transparently from then on.

Holding the connection open through the boot would be nicer, but Minecraft's login timeout is well below the time a 300-mod server needs to start. Disconnect-with-a-reason is the honest behaviour and matches what established sleep proxies do.

### Eviction rules

One slot means two players wanting two different versions is a genuine conflict. The rules that keep it predictable:

| Situation | Behaviour |
|---|---|
| Resident server has zero players | Evict immediately, boot the requested version |
| Resident server has players online | Refuse; report which version is up and how many are on it |
| Zero players for 15 minutes | Stop, release the slot |
| Conflict test running, player arrives | Abort the test, requeue it, boot the server |

A test costs a few minutes and can simply be re-run. A player's patience cannot. Tests are always preemptible.

This limitation is the load-bearing compromise of the whole design, and it disappears at 32 GB. See [Memory Budget](Memory-Budget).

## Components

| Component | Responsibility | Scope |
|---|---|---|
| **Slot scheduler** | Owns the memory budget. The only component permitted to start or stop a JVM. Grants, queues, evicts. | Shared |
| **Minecraft port proxy** | Holds 25565–25567. Answers server-list pings for sleeping servers, triggers wakes, forwards traffic once a server is up. Knows player counts. | Shared |
| **Manager** | Reconciles the sheet against reality: ingest, resolve, static-check, propose, validate, deploy, write back. | Per version |
| **Conflict tester** | Boots a candidate set in a throwaway session under a hard memory cap, judges it, destroys the directory. | Shared |
| **Mod store** | Content-addressed jar storage. All server and test mod directories are hardlinks into it. | Shared |
| **Caddy** | Public HTTPS, static website, read-only API. | Shared |

Per-version state is isolated under `/var/minecraftai/26.x`. The scheduler, proxy, store and website are deliberately **shared singletons**, because each arbitrates a genuinely global resource. Three independent managers each free to start a 10 GB JVM would OOM the host on their first simultaneous decision.

## Request paths

**A player joining.** Client → proxy (25565–25567) → scheduler (wake request) → resident JVM. Once the server is up the proxy forwards TCP directly; it stays in the path so it always knows player counts and can enforce idle-stop.

**A visitor browsing.** Browser → Caddy (443) → manager API on loopback. The site is static; only the status and mod-list endpoints are dynamic.

**A validation run.** Manager → scheduler (request slot) → tester → verdict recorded → sheet written back.

The Swift services in v1 bound to loopback behind Caddy, and that boundary is worth keeping: nothing but Caddy and the Minecraft proxy should listen on a public interface.

## Filesystem layout

```
/var/minecraftai/
├── shared/
│   ├── store/<sha256>.jar        content-addressed mod jars
│   ├── state.db                  modsets, verdicts, conflict graph
│   └── scheduler.sock
├── 26.1/
│   ├── sets/<digest>/            materialized mod sets (hardlinks)
│   ├── current -> sets/<digest>  the deployed set
│   ├── world/
│   └── logs/
├── 26.2/  …
├── 26.3/  …
├── test/
│   └── <run-id>/                 throwaway session, deleted after
└── web/
    └── site/public/              served by Caddy
```

Materialized sets are hardlinks into the store, so keeping the last several validated sets on disk for instant rollback costs almost nothing.

## Storage

Three versions of ~300 mods averaging 8 MB is about 7 GB naive. Deduplicated through the content store — many mods are byte-identical across versions — it is closer to 4–5 GB. A test scratch directory costs essentially zero bytes and materializes instantly.

Blobs in the store with no referencing modset are prunable, but pruning should keep anything referenced by a retained rollback target.

## Deliberate non-goals

- **No containers per server.** On a 16 GB host the isolation is not worth the overhead; cgroup limits via `systemd-run` give the memory enforcement that actually matters.
- **No always-on three-server illusion.** Sleeping servers are visible as sleeping. Pretending otherwise would mean lying in the UI about why a join failed.
- **No client-side testing.** v1 ran headless client soaks with a real Minecraft account. It caught real problems but made every bisection boot enormously expensive. Server-side boot validation is the scope here.
