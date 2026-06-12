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
```

## Public URLs

```text
http://91.99.176.243/
http://91.99.176.243/api/v1/status
http://91.99.176.243/downloads/current-release.json
```
