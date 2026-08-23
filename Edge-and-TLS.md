# Edge and TLS

> **Built.** Unlike the rest of this wiki, the edge configuration exists and is tested: [`caddy/`](https://github.com/Pummelchen/MinecraftAI/tree/main/caddy) in the repository. It has not yet been cut over on the VPS.

A **master Caddy** owns ports 80 and 443 for the whole host, terminates TLS and HTTP/3, and routes by Host header to each project. Latest Caddy from the official apt repository — not the Debian or Homebrew build, both of which lag.

```
:80 :443   master Caddy ──┬──▶ /var/minecraftai/web/site/public   (static)
  TLS + h3                ├──▶ 127.0.0.1:8787                     (mod engine API)
                          └──▶ 127.0.0.1:88xx                     (other /var/* projects)
```

## Why a master edge, and how it resolved the certificate problem

An earlier draft put Caddy on port 8877, because 80 and 443 were held by other services. That produced a hard blocker: **Let's Encrypt validates only on port 80 or port 443**, never a custom port, and DNS-01 was impossible because `nip.io` is a public wildcard resolver whose zone we do not control. All three ACME challenge types were closed at once, and Caddy could not obtain a certificate at all.

The master edge dissolves that rather than working around it. Ports 80 and 443 can only be held once, so whichever process holds them is the only one that can obtain certificates — centralising them means **every** project gets automatic HTTPS on a clean URL, instead of each fighting for a certificate none of them can get.

Consequences:

- No `:8877` in any URL. The address is `https://minecraft.91.99.176.243.nip.io`.
- No certificate files to copy, no renewal hooks, no coupling to another service's config.
- The other `/var/*` projects that need a nip.io site get the same treatment for free.

`nip.io` accepts arbitrary prefixes against one IP, so every project can have its own hostname on this host.

## Layout

| Path | Purpose |
|---|---|
| `caddy/Caddyfile` | Master config: global options and one import. Adding a project never edits it. |
| `caddy/projects/*.caddy` | One fragment per project, owned by that project. |
| `caddy/projects/EXAMPLE.caddy.template` | Starting point for a new project. |
| `caddy/systemd/caddy.service.d/override.conf` | Points the packaged unit at `/var/caddy`. |
| `caddy/scripts/validate.sh` | Validates master and every fragment. No root. |
| `caddy/scripts/test-edge.sh` | Runs the real config against a scratch root and stub API. No root. |
| `caddy/scripts/install.sh` | Stages onto the VPS. Starts nothing, takes no port. |
| `caddy/MIGRATION.md` | Taking 80 and 443 from whatever holds them now. |

Import paths are relative to the Caddyfile, so the same config validates from a checkout and runs from `/var/caddy`.

## Three conventions that are load-bearing

**Environment indirection.** Paths, upstreams and hostnames use `{$VAR:default}`, with production values as the defaults. The overrides are what let the config be validated and exercised without root — and a config that can only be checked on the production host is a config nobody checks. This is v1's pattern, and it was one of the things v1 got right.

**Order-sensitive directives go inside `route`.** Caddy sorts directives by its own standard order, not the order written. A `respond` guarding sensitive paths, placed beside `handle`, executes *after* `file_server` — serving the very files it exists to block, with a 200 and no error anywhere. This was a real bug in the first draft, caught by `test-edge.sh` rather than in production.

**Only the master does TLS.** A project running its own Caddy needs `auto_https off`, or it attempts ACME, fails because it cannot bind 80 or 443, and retries forever.

## HTTP/3 and QUIC

Enabled by default in Caddy 2.6 and later; the old `experimental_http3` flag no longer exists. Set explicitly in the master's global options so it survives review.

Two operational requirements that are easy to miss:

- **UDP 443 must be open** in the firewall. QUIC runs over UDP on the same port number as the TCP listener. Opening only TCP produces a site that works while silently never using HTTP/3.
- **The first request is always TCP.** The browser learns about HTTP/3 from the `Alt-Svc` header on that response and upgrades afterwards.

Verify with:

```sh
curl -sS --http3 -o /dev/null -w '%{http_version}\n' https://minecraft.91.99.176.243.nip.io
```

## Adding a project

No window and no risk:

```sh
cp EXAMPLE.caddy.template /var/caddy/projects/myproject.caddy
sudo systemctl reload caddy
```

A reload with an invalid config **fails and keeps the running config**, so a bad fragment is a failed deploy rather than an outage.

## Does a project need its own Caddy?

Usually not. A fragment can serve static files and proxy an app directly, which is what `minecraftai.caddy` does — the mod site is static files plus one API route, and a second Caddy would add a process and a hop for nothing.

A dedicated instance earns its place when a project needs its own cache and header policy, independent reloads, a pinned Caddy version, or runs in a container. Decide per project rather than as a rule.

## Certificate rate limits

Let's Encrypt allows 50 certificates per registered domain per week. That is comfortable only if `nip.io` is on the Public Suffix List, making each `<name>.nip.io` its own registered domain rather than all of them sharing a single bucket with every nip.io user in the world.

It is believed to be listed — that is why nip.io works with Let's Encrypt at all — but **verify before a dozen projects depend on it.** And do not enable `on_demand_tls` without an `ask` endpoint: every hostname under `*.91.99.176.243.nip.io` points at this host, so anyone could trigger issuance with an arbitrary SNI and exhaust the limit.

The durable answer, if the project count keeps growing, is a domain we control plus a **wildcard certificate via DNS-01**: one certificate covering everything, no per-hostname issuance, no rate-limit exposure, and no raw IP in any URL a person has to type.

## Installing latest Caddy

```sh
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' \
  | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' \
  | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update && sudo apt install caddy
```

The development machine should track the same major version so edge tests exercise the behaviour production has.

## Cutover

The master must actually own 80 and 443, so whatever holds them today has to be dealt with first. That is the one genuinely risky step in this design and it has its own runbook — see [`caddy/MIGRATION.md`](https://github.com/Pummelchen/MinecraftAI/blob/main/caddy/MIGRATION.md). Nothing in `install.sh` starts Caddy or touches a port.
