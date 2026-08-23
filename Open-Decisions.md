# Open Decisions

> **Design stage.** These are unresolved. Nothing should be built on an assumed answer.

## Shapes the design

### Does the mod set change often enough to need auto-discovery?

Version resolution is currently **pinned** — resolve once, freeze, update only on explicit request. That keeps validated sets validated and avoids surprise churn from upstream releases.

The open half is whether the system should *notice* newer builds and surface them as suggestions without acting on them. That is cheap to add and easy to ignore; it becomes worthwhile only if you find yourself checking for updates by hand.

### How many concurrent test sessions?

Bisection gets faster the more branches can be evaluated at once, so the concurrency cap is a direct trade against how much of the host a validation campaign is allowed to occupy while players are on.

A configured number, defaulting low and raised once real boot behaviour is observed, is the safe starting point. It is a tuning value rather than a structural decision.

### Which version is "live"?

The deploy gate distinguishes staging versions, which redeploy themselves, from the live version, which waits for approval. Which of 26.1, 26.2 and 26.3 holds that role — and whether it moves as versions mature — needs stating.

## Low stakes

### Implementation language

Needs to read zip entries, speak HTTP, supervise processes and query the Minecraft Server List Ping protocol.

Go is the natural fit: single static binary on Debian, good process and network handling, trivial deployment. The retired system's Swift is workable but buys nothing here, and its DuckDB linkage was a persistent build complication.

### State store

SQLite. The data is small and write-frequent, which is the opposite of what DuckDB is good at — DuckDB is columnar and analytical, and v1's use of it for transactional state was a poor fit. There is no reason to inherit that choice.

### The sheet itself

Once the three tabs exist and are populated, share them with the service account. The column contract in [Sheet Contract](Sheet-Contract) should be validated against real rows before anything is built around it.

## Decided

Recorded here so they are not relitigated:

| Question | Decision |
|---|---|
| Concurrency | All three servers run continuously. Confirmed against how this host has already been run. |
| Conflict test depth | Boot plus idle soak. RCON smoke tests are a possible later tier; client-side soak is out of scope. |
| Version resolution | Pin exact files; update only on explicit request. |
| Deploy authorization | Staging deploys itself; live waits for operator approval. |
| Unit of validation | The modset, not the individual mod. |
| Server status source | Query each Minecraft server over Server List Ping, not manager self-reporting. |
