# MinecraftAI

A mod release and conflict-validation system for three NeoForge Minecraft servers on a single 16 GB VPS.

> **Status: design stage.** Nothing described in this wiki is implemented. These pages record the intended architecture and the reasoning behind it, so that the decisions are reviewable before any code is written. Where a decision is still open it is marked as such rather than presented as settled.

## The problem this solves

Three Minecraft versions — 26.1, 26.2 and 26.3 — each run NeoForge with roughly 300 mods, and each carries a different collection because mods do not all support every version.

That much is bookkeeping. The real difficulty is that **mods individually compatible with a server version are frequently incompatible with each other.** A pair boots fine until a third mod joins them; a mixin collides; two mods claim the same registry ID. Mod metadata predicts only a fraction of this, so the only trustworthy verdict comes from booting a server with that exact set of files.

No mod set reaches a live server until a throwaway session has proven it boots clean.

## Three ideas the design rests on

**Memory is one schedulable slot.** Three 300-mod servers need about 30 GB and the host has 16 GB. Rather than pretending otherwise, the design makes the scarcity explicit: servers sleep until a player wants them, and the conflict tester queues for the same slot. See [Memory Budget](Memory-Budget).

**The mod set is the unit, not the mod.** A mod is never validated alone — it is validated as part of a set. The exact file list is hashed into a *modset digest* that behaves like a lockfile, and verdicts, deployments and rollbacks all attach to that digest. See [Modset Model](Modset-Model).

**Localize failures by bisecting the change.** The last validated set is proven good and you typically change six mods, not three hundred. Delta-debugging the change finds the culprit in about five boots. See [Bisection](Bisection).

## Pages

| Page | Contents |
|---|---|
| [Architecture](Architecture) | Components, operating model, filesystem layout |
| [Memory Budget](Memory-Budget) | The binding constraint and its arithmetic |
| [Modset Model](Modset-Model) | Digests, content store, conflict graph, state machine |
| [Conflict Testing](Conflict-Testing) | The two detection tiers and the session lifecycle |
| [Bisection](Bisection) | Fault localization and its cost model |
| [Sheet Contract](Sheet-Contract) | Google Sheets column ownership |
| [Website](Website) | Pages, API, and honest latency measurement |
| [Deployment and Rollback](Deployment-and-Rollback) | The live gate and recovery |
| [Open Decisions](Open-Decisions) | What is still undecided |
| [v1 Archive](v1-Archive) | The retired implementation and what to keep from it |

## Settled so far

| Decision | Choice |
|---|---|
| Conflict test depth | Boot plus idle soak — reach `Done (…)!`, clean logs, hold several minutes |
| Mod version resolution | Pin exact files; update only on explicit request |
| Deploy authorization | Staging deploys itself; the live server waits for operator approval |
| Concurrency | One resident server at a time, wake on join, stop when idle |
