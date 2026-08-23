# Open Decisions

> **Design stage.** These are unresolved. Nothing should be built on an assumed answer to a blocking item.

## Blocking

### Cutting the master edge over

The [master edge](Edge-and-TLS) is built and tested, but it only works once it owns ports 80 and 443 — and something else holds them today, serving other projects on this host.

Needed before cutover: what is listening on 80 and 443, and every hostname it answers for. Each becomes a project fragment, either proxying to the incumbent on a loopback port or reimplemented in Caddy. The runbook is [`caddy/MIGRATION.md`](https://github.com/Pummelchen/MinecraftAI/blob/main/caddy/MIGRATION.md).

This is the one step in the whole design that can take every site on the host offline, so it wants a window and a rehearsed rollback rather than a convenient moment.

## Shapes the design

### How many concurrent test sessions?

Bisection gets faster the more branches run at once, so the cap trades directly against how much of the host a validation campaign occupies while players are on. Default of 2, raised once real boot behaviour is observed. A tuning value rather than a structural decision.

### Should the engine watch for mod updates?

Resolution is pinned, which keeps validated sets validated and avoids churn. The open half is whether the engine should *notice* newer builds and surface them in the sheet as suggestions without acting on them.

Cheap to add and easy to ignore; worth it only if you find yourself checking project pages by hand.

### Which version starts as live?

The live role is a column and `version promote` moves it, so this is a starting value rather than an architectural choice — but it needs setting before the deploy gate means anything.

### Is `nip.io` on the Public Suffix List?

Determines whether each project hostname gets its own Let's Encrypt rate-limit bucket or they all share one with every nip.io user worldwide. Believed listed, but worth confirming before many projects depend on it — and an argument for a real domain with a wildcard certificate if the project count grows.

## Low stakes

### The sheet itself

Once the three tabs exist and are populated, share the spreadsheet with the service account's generated address. The column contract in [Sheet Contract](Sheet-Contract) should be validated against real rows before anything is built around it.

### CurseForge API access

CurseForge requires an API key for programmatic access; Modrinth does not. Needs requesting before resolution can cover CurseForge-hosted mods.

## Decided

Recorded here so they are not relitigated:

| Question | Decision |
|---|---|
| Language | Swift 6.3.3 |
| Process model | One engine for all versions and the website, not one service per version |
| Web server | Latest Caddy from the official apt repository. One master edge owning 80 and 443 for the whole host, HTTP/3 and QUIC, routing by hostname to each project. |
| Concurrency | All three servers run continuously |
| Conflict test depth | Boot plus idle soak. RCON smoke is a possible later tier; client soak is out of scope. |
| Version resolution | Pin exact files; update only on explicit request |
| Deploy authorization | Staging deploys itself; live waits for operator approval |
| Live role | A column in the version table, moved by `version promote` |
| Unit of validation | The modset, not the individual mod |
| Server status source | Server List Ping against each server, not engine self-reporting |
| State store | Local SQLite in WAL mode via GRDB. WAL lets website reads run without blocking the reconciliation loop. DuckDB is a poor fit for small write-frequent state and a native-linkage burden. |
| Public address | `https://minecraft.91.99.176.243.nip.io` — no port, because the master owns 443. |
| Version handling | Data in a table. No version string in source, config, units, routes or the site. |
