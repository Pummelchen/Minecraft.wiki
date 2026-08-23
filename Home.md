# MinecraftAI

A mod release and conflict-validation system for three NeoForge Minecraft servers.

> **Status: design stage.** Nothing described in this wiki is implemented. These pages record the intended architecture and the reasoning behind it, so the decisions are reviewable before any code is written. Where a decision is still open it is marked as such rather than presented as settled.

## The problem this solves

Three Minecraft versions — 26.1, 26.2 and 26.3 — each run NeoForge with roughly 300 mods, and each carries a different collection because mods do not all support every version.

That much is bookkeeping. The real difficulty is that **mods individually compatible with a server version are frequently incompatible with each other.** A pair boots fine until a third mod joins them; a mixin collides; two mods claim the same registry ID. Mod metadata predicts only a fraction of this, so the only trustworthy verdict comes from booting a server with that exact set of files.

No mod set reaches a live server until a throwaway session has proven it boots clean.

## Three ideas the design rests on

**The mod set is the unit, not the mod.** A mod is never validated alone — it is validated as part of a set. The exact file list is hashed into a *modset digest* that behaves like a lockfile, and verdicts, deployments and rollbacks all attach to that digest. See [Modset Model](Modset-Model).

**Localize failures by bisecting the change.** The last validated set is proven good and you typically change six mods, not three hundred. Delta-debugging the change finds the culprit in two or three parallel rounds. See [Bisection](Bisection).

**Conflicts are remembered.** Every proven incompatibility becomes a permanent edge in a conflict graph and never costs another boot. Combined with reading mod metadata straight out of the jars, most conflicts eventually get caught before a JVM ever starts. See [Conflict Testing](Conflict-Testing).

## Pages

| Page | Contents |
|---|---|
| [Architecture](Architecture) | Components, operating model, filesystem layout |
| [Modset Model](Modset-Model) | Digests, content store, conflict graph, state machine |
| [Conflict Testing](Conflict-Testing) | Detection tiers and session lifecycle |
| [Bisection](Bisection) | Fault localization and its cost model |
| [Sheet Contract](Sheet-Contract) | Google Sheets column ownership |
| [Website](Website) | Pages, API, and honest latency measurement |
| [Deployment and Rollback](Deployment-and-Rollback) | The live gate and recovery |
| [Open Decisions](Open-Decisions) | What is still undecided |
| [v1 Archive](v1-Archive) | The retired implementation and what to keep from it |

## Settled so far

| Decision | Choice |
|---|---|
| Concurrency | All three servers run continuously; test sessions are additional short-lived servers |
| Conflict test depth | Boot plus idle soak — reach `Done (…)!`, clean logs, hold several minutes |
| Mod version resolution | Pin exact files; update only on explicit request |
| Deploy authorization | Staging deploys itself; the live server waits for operator approval |
| Unit of validation | The modset, not the individual mod |
