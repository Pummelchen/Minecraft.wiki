# Decision record

Decisions that are settled, recorded here so they are not relitigated. Open questions and open work
live in the [Project Tracker](Project-Tracker); the build plan and its phases live in the
repository's [`PLAN.md`](https://github.com/Pummelchen/Minecraft/blob/main/PLAN.md).

| Question | Decision |
| --- | --- |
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
