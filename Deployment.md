# Deployment

This page describes the Swift/DuckDB deployment shape.

## Repository Layout

```text
Client App
Server App
Live Backup
```

## VPS Runtime Layout

Recommended root:

```text
/opt/pummelchen-swift
```

Recommended subpaths:

```text
/opt/pummelchen-swift/bin
/opt/pummelchen-swift/runtime
/opt/pummelchen-swift/runtime/data
/opt/pummelchen-swift/runtime/site/public
```

## Build Server Binary

On Debian 13:

```text
swift build -c release \
  --package-path "/opt/pummelchen-swift/Server App/PummelchenServer" \
  --product pummelchen-server
```

Install binary:

```text
install -m 0755 \
  "/opt/pummelchen-swift/Server App/PummelchenServer/.build/release/pummelchen-server" \
  /opt/pummelchen-swift/bin/pummelchen-server
```

## Smoke Test

```text
/opt/pummelchen-swift/bin/pummelchen-server smoke \
  --project-root /opt/pummelchen-swift/runtime
```

## Start Service

```text
systemctl enable --now pummelchen-swift-server.service
```

## Verify

```text
systemctl is-active pummelchen-swift-server.service
systemctl is-active nginx.service
curl http://127.0.0.1:8787/api/v1/status
curl http://127.0.0.1/api/v1/status
curl https://pummelchen.91.99.176.243.nip.io/api/v1/status
```

## Public URLs

```text
https://pummelchen.91.99.176.243.nip.io/
https://pummelchen.91.99.176.243.nip.io/api/v1/status
https://pummelchen.91.99.176.243.nip.io/downloads/current-release.json
http://91.99.176.243/
http://91.99.176.243:7788/
```

The raw HTTP/IP URLs are redirect-only compatibility endpoints. They should not serve application content directly.

## Domain And TLS

The live HTTPS hostname is:

```text
pummelchen.91.99.176.243.nip.io
```

The hostname resolves through nip.io to `91.99.176.243`. Do not use `pummelchen.nip.io` unless a real DNS record is added elsewhere; it does not resolve to the VPS.

Certificate management:

```text
certbot certificates
systemctl status certbot.timer --no-pager
certbot renew --dry-run
```

The active certificate path is:

```text
/etc/letsencrypt/live/pummelchen.91.99.176.243.nip.io/fullchain.pem
/etc/letsencrypt/live/pummelchen.91.99.176.243.nip.io/privkey.pem
```

The certificate currently expires on `2026-09-10` and is renewed by `certbot.timer`.
