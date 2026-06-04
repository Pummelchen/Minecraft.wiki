# Deployment and Releases

## Source Repository

Source repo:

```text
https://github.com/Pummelchen/MinecraftServer
```

The GitHub repository tracks source code, docs, configs, monitoring files, URL
batch inputs, and lightweight CSV exports. It intentionally excludes:

- Runtime upload tokens.
- Live SQLite databases.
- SQLite backups.
- Built ZIP, MRPack, and DMG packages.
- Generated `site/public` output.
- Logs and Python bytecode.

## Deploy Source Changes To VPS

From a local checkout:

```bash
rsync -av scripts/ root@91.99.176.243:/var/minecraft_mods/scripts/
rsync -av nginx/ root@91.99.176.243:/var/minecraft_mods/nginx/
rsync -av cron/ root@91.99.176.243:/var/minecraft_mods/cron/
rsync -av systemd/ root@91.99.176.243:/var/minecraft_mods/systemd/
rsync -av README.md PRODUCTION_AUDIT.md root@91.99.176.243:/var/minecraft_mods/
```

Then install live config:

```bash
install -m 0644 /var/minecraft_mods/systemd/pummelchen-client-log-receiver.service /etc/systemd/system/
install -m 0644 /var/minecraft_mods/systemd/pummelchen-live-stats.service /etc/systemd/system/
install -m 0644 /var/minecraft_mods/systemd/pummelchen-live-stats.timer /etc/systemd/system/
install -m 0644 /var/minecraft_mods/nginx/pummelchen-server.conf /etc/nginx/sites-available/
install -m 0644 /var/minecraft_mods/cron/pummelchen-daily-update /etc/cron.d/
install -m 0644 /var/minecraft_mods/cron/pummelchen-status-site /etc/cron.d/
systemctl daemon-reload
systemctl restart pummelchen-client-log-receiver.service
systemctl restart pummelchen-live-stats.service
systemctl reload nginx
```

## Release Discipline

Current release artifacts are generated from `/var/minecraft_26.1.2/client-package`:

- `minecraft_26.1.2_client_macos_apple_silicon.zip`
- `minecraft_26.1.2_client_macos_apple_silicon.zip.sha256`
- `pummelchen-server-26.1.2.mrpack`
- `Pummelchen-Client-Installer.dmg`

The next major improvement is immutable releases:

- Store release ID, checksums, DB snapshot, mod manifest, changelog, test status,
  and client package hash.
- Let clients pin to a release ID.
- Add one-command rollback to the previous known-good release.

Until that exists, treat every package rebuild as a release and record the
generated checksums in the README or an operator note.
