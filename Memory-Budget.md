# Memory Budget

> **Design stage.** Figures below are engineering estimates for a ~300-mod NeoForge server, not measurements from this host. Confirm against the real VPS before building — see [Open Decisions](Open-Decisions).

This is the constraint that determines the rest of the architecture. Read it first.

## The arithmetic

A 300-mod NeoForge server on a modern Minecraft version needs approximately:

- **8 GB heap** — the usual working figure for a mod set this size.
- **~1 GB Metaspace** — hundreds of mods mean tens of thousands of loaded classes, and Metaspace is not part of the heap.
- **~1 GB** JVM overhead: code cache, thread stacks, direct buffers, GC structures.

That is roughly **10 GB resident per server**.

| Resident component | Memory | Note |
|---|---|---|
| Debian, sshd, journald | ~0.5 GB | Baseline |
| Caddy | ~50 MB | Website and TLS |
| Minecraft port proxy | ~20 MB | Fronts 25565–25567 |
| Manager daemon | ~150 MB | Serves all three versions |
| One 300-mod NeoForge JVM | ~10 GB | Xmx 8G + ~1 GB Metaspace |
| **One server resident** | **~10.7 GB** | Leaves ~5 GB headroom |
| **Three servers resident** | **~30.7 GB** | **14.7 GB over budget** |

Three concurrent servers exceed a 16 GB host by roughly 14.7 GB. This is not a tuning problem; it is a factor-of-two problem.

## Why shrinking the heaps is not the answer

Setting each server to a 4 GB heap to force three into 16 GB produces a worse outcome than not fitting at all.

A 300-mod set on a 4 GB heap spends its life in near-continuous garbage collection. The symptoms are tick lag, connection timeouts and watchdog crashes — which is **exactly what a mod conflict looks like**. The system exists to distinguish "these mods conflict" from "this server is unhealthy", and deliberately starving the heap destroys that distinction at the source.

Every conflict verdict would become suspect. That is not an acceptable trade for concurrency.

## The consequence: one schedulable slot

Memory is modelled as a single budget with one holder at a time. Candidates for the slot are the three Minecraft servers and the conflict tester.

The scheduler is expressed as a **budget in megabytes**, not as a count of slots. Two reasons:

1. If the host is upgraded, raising one number admits a second resident server with no structural change.
2. A future lighter mod set can declare a smaller budget and share the host, without special-casing.

See [Architecture](Architecture) for how the slot is arbitrated and how servers sleep.

## Headroom is not slack

The ~5 GB left over is working memory, not spare capacity:

- Page cache for world and mod files — significant, and it is what keeps chunk loading fast.
- GC spikes: peak RSS during a full collection exceeds steady state.
- World save bursts.
- Whatever the kernel needs to avoid reclaiming under pressure.

Allocating a second server into this headroom is the failure mode to avoid.

## At 32 GB the design gets simpler

If the host can be upgraded, most of the awkwardness disappears:

- Two servers resident plus the tester, or three with tuned heaps.
- No eviction rule — players stop competing for the slot.
- Conflict tests run during the day instead of only in quiet hours, which shortens every validation cycle.

This is the single highest-leverage change available and it *removes* design complexity rather than adding it. It is worth pricing before committing to single-slot operation.
