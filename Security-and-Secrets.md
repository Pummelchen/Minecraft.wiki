# Security and Secrets

## Do Not Commit

The following must not be committed to git:

- `client-package/tools/upload-token.txt`
- `/var/minecraft_mods/secrets/client-log-upload.token`
- live SQLite databases
- SQLite backups
- generated packages
- generated `site/public` output
- logs and crash bundles
- SSH credentials or passwords

The source repository keeps only:

```text
client-package/tools/upload-token.txt.example
```

## Upload Token

The client log upload token is a shared runtime secret. It is required by
installed clients and by the VPS upload receiver.

Production path:

```text
/var/minecraft_mods/secrets/client-log-upload.token
```

Client package path:

```text
/var/minecraft_26.1.2/client-package/tools/upload-token.txt
```

If the token leaks:

1. Generate a new token on the VPS.
2. Replace the token in the active client package.
3. Rebuild client ZIP/MRPack.
4. Regenerate status site.
5. Ask clients to reinstall or update through the managed package path.

## Service Hardening

The client log receiver and live stats writer use systemd sandboxing:

- `NoNewPrivileges=true`
- `PrivateTmp=true`
- `PrivateDevices=true`
- `ProtectSystem=strict`
- `ProtectHome=true`
- limited `ReadWritePaths`
- kernel/control-group protection
- native syscall architecture

## Public Surface

Public ports intentionally used by this project:

- `7788/tcp`: nginx status/install site.
- `25565/tcp`: Minecraft server.

The Client Doctor receiver listens only on localhost and is proxied by nginx.
Prometheus exporters should stay bound to localhost.

## Git Secret Check

Before pushing:

```bash
token="$(cat client-package/tools/upload-token.txt)"
if git grep -q -- "$token" HEAD; then
  echo "secret token is committed"
  exit 1
fi
```
