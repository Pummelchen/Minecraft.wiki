# Open Decisions

> **Design stage.** These are unresolved. Nothing should be built on an assumed answer to a blocking item.

## Blocking

### Confirm the memory ceiling

Exact RAM, core count and disk on the VPS. Every figure in [Memory Budget](Memory-Budget) is an engineering estimate for a ~300-mod NeoForge server, not a measurement from this host.

If 32 GB is affordable the operating model changes materially: two servers resident, tests during the day, no eviction rule, and less machinery overall. This is worth pricing before committing to single-slot operation, because the upgrade *removes* design complexity rather than adding it.

## Shapes the design

### Do all three versions need to feel "always on"?

If players expect to hop freely between versions, the eviction rule will frustrate them and the memory upgrade stops being optional.

If 26.2 is the real server and the other two are for testing and migration, the single-slot design is comfortable and the limitation is close to invisible.

The answer determines how much the eviction rule actually costs, and it is a question about how the servers are used rather than about the architecture.

### Does the mod set change often enough to need auto-discovery?

Version resolution is currently **pinned** — resolve once, freeze, update only on explicit request. That keeps validated sets validated and avoids surprise churn.

The open half is whether the system should *notice* newer builds and surface them as suggestions without acting. That is cheap to add and easy to ignore; it becomes worthwhile only if you find yourself checking for updates by hand.

## Low stakes

### Implementation language

Needs to read zip entries, speak HTTP, supervise processes, and hold long-lived TCP for the proxy.

Go is the natural fit: single static binary on Debian, good process and network handling, trivial deployment. The retired system's Swift is workable but buys nothing here, and its DuckDB linkage was a persistent build complication.

### State store

SQLite. The data is small and write-frequent, which is the opposite of what DuckDB is good at — DuckDB is columnar and analytical, and v1's use of it for transactional state was a poor fit. There is no reason to inherit that choice.

### The sheet itself

Once the three tabs exist and are populated, share them with the service account. The column contract in [Sheet Contract](Sheet-Contract) should be validated against real rows before anything is built around it.

## Decided

Recorded here so they are not relitigated:

| Question | Decision |
|---|---|
| Conflict test depth | Boot plus idle soak. RCON smoke tests are a possible later tier; client-side soak is out of scope. |
| Version resolution | Pin exact files; update only on explicit request. |
| Deploy authorization | Staging deploys itself; live waits for operator approval. |
| Concurrency | One resident server, wake on join, stop after 15 idle minutes. |
| Unit of validation | The modset, not the individual mod. |
