# Open Decisions

> **Design stage.** These are unresolved. Nothing should be built on an assumed answer to a blocking item.

## Blocking

### How does Caddy get a TLS certificate?

Ports 80 and 443 are held by other services and the public hostname is under `nip.io`, so **all three ACME challenge types are unavailable**: HTTP-01 needs port 80, TLS-ALPN-01 needs port 443, and DNS-01 needs a TXT record in a zone we do not control.

Caddy on 8877 therefore cannot obtain this certificate itself. The options, ranked in [Edge and TLS](Edge-and-TLS):

1. **Use a domain we control** and issue via DNS-01 — removes the problem permanently and gives players an address without a raw IP in it.
2. **Borrow a certificate** from whatever owns 443 and point Caddy at the files, with a reload hook on renewal.
3. **Proxy the ACME challenge path** from port 80 — viable, but couples our renewal to another service's configuration.

Nothing serves HTTPS until this is decided.

### Does the public URL carry a port?

`https://pummelchen.91.99.176.243.nip.io` resolves to port 443, which belongs to another service. The working address is `https://pummelchen.91.99.176.243.nip.io:8877` unless something on 443 forwards to us.

A URL with a port in it is a URL players mistype. Worth deciding deliberately rather than discovering after the site is announced.

## Shapes the design

### How many concurrent test sessions?

Bisection gets faster the more branches run at once, so the cap trades directly against how much of the host a validation campaign occupies while players are on. Default of 2, raised once real boot behaviour is observed. A tuning value rather than a structural decision.

### Should the engine watch for mod updates?

Resolution is pinned, which keeps validated sets validated and avoids churn. The open half is whether the engine should *notice* newer builds and surface them in the sheet as suggestions without acting on them.

Cheap to add and easy to ignore; worth it only if you find yourself checking project pages by hand.

### Which version starts as live?

The live role is a column and `version promote` moves it, so this is a starting value rather than an architectural choice — but it needs setting before the deploy gate means anything.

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
| Web server | Latest Caddy from the official apt repository, port 8877, HTTP/3 and QUIC |
| Concurrency | All three servers run continuously |
| Conflict test depth | Boot plus idle soak. RCON smoke is a possible later tier; client soak is out of scope. |
| Version resolution | Pin exact files; update only on explicit request |
| Deploy authorization | Staging deploys itself; live waits for operator approval |
| Live role | A column in the version table, moved by `version promote` |
| Unit of validation | The modset, not the individual mod |
| Server status source | Server List Ping against each server, not engine self-reporting |
| State store | Local SQLite in WAL mode via GRDB. WAL lets website reads run without blocking the reconciliation loop. DuckDB is a poor fit for small write-frequent state and a native-linkage burden. |
| Version handling | Data in a table. No version string in source, config, units, routes or the site. |
