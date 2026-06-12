# Operations

This page describes day-to-day administration for the Swift/DuckDB system.

## Health Checks

Server service:

```text
systemctl status pummelchen-swift-server.service --no-pager
```

nginx:

```text
systemctl status nginx --no-pager
nginx -t
```

Public API:

```text
curl http://91.99.176.243/api/v1/status
```

Downloads:

```text
curl http://91.99.176.243/downloads/current-release.json
```

## Release Operations

Every release should have:

- Release ID.
- Creation timestamp.
- Activation timestamp.
- Minecraft version.
- Loader version.
- Client sync manifest.
- Client archive checksum.
- Modpack checksum.
- Release notes.

## Safe World Operations

World operations must be explicit jobs.

Required safeguards:

- Confirm destructive actions explicitly.
- Stop the Minecraft server before replacing world data.
- Back up the current world first.
- Install required datapacks before startup.
- Reapply required gamerules.
- Pregenerate the configured spawn radius.
- Verify no stray force-loaded chunks remain.
- Record the job result in DuckDB.

## Static Website

The website is served from:

```text
/opt/pummelchen-swift/runtime/site/public
```

It may include:

- Main server monitor page.
- Failed mods page.
- Tested updates data.
- Live stats data.
- Current release data.

## Logs

Important logs:

```text
journalctl -u pummelchen-swift-server.service
/var/log/nginx/access.log
/var/log/nginx/error.log
```
