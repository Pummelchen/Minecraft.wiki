# Troubleshooting

## Website Does Not Load

Check nginx:

```text
systemctl status nginx --no-pager
nginx -t
ss -lntup | grep -E ':(80|443|7788)\b'
```

Check local page:

```text
curl http://127.0.0.1/
curl http://127.0.0.1:7788/
```

Check public page:

```text
curl https://pummelchen.91.99.176.243.nip.io/
curl http://91.99.176.243/
curl http://91.99.176.243:7788/
```

The HTTP checks should return `301 Moved Permanently` to the HTTPS hostname.

If HTTPS fails, check the certificate and vhost:

```text
certbot certificates
openssl x509 -in /etc/letsencrypt/live/pummelchen.91.99.176.243.nip.io/fullchain.pem -noout -subject -issuer -dates
nginx -T | grep -A80 'server_name pummelchen.91.99.176.243.nip.io'
```

## API Does Not Respond

Check service:

```text
systemctl status pummelchen-swift-server.service --no-pager
journalctl -u pummelchen-swift-server.service --no-pager -n 100
```

Check direct API:

```text
curl http://127.0.0.1:8787/api/v1/status
```

Check proxied API:

```text
curl https://pummelchen.91.99.176.243.nip.io/api/v1/status
curl http://127.0.0.1/api/v1/status
```

## Release Metadata Fails

Verify required files:

```text
test -f /opt/pummelchen-swift/runtime/site/public/downloads/current-release.json
test -f /opt/pummelchen-swift/runtime/site/public/downloads/releases/<release-id>/client-sync-manifest.tsv
```

Run smoke check:

```text
/opt/pummelchen-swift/bin/pummelchen-server smoke \
  --project-root /opt/pummelchen-swift/runtime
```

## Client Downloads Fail

Check manifest URL paths against static files:

```text
curl https://pummelchen.91.99.176.243.nip.io/downloads/current-release.json
curl https://pummelchen.91.99.176.243.nip.io/downloads/releases/<release-id>/client-sync-manifest.tsv
```

Then test one file listed in the manifest:

```text
curl -I https://pummelchen.91.99.176.243.nip.io/downloads/releases/<release-id>/client-files/mods/<file>
```

## DuckDB Problems

Verify the database exists and is readable by the service user:

```text
ls -lh /opt/pummelchen-swift/runtime/data/pummelchen.duckdb
```

If the service reports write failures, check file ownership and the systemd `ReadWritePaths` setting.

## Certificate Renewal Problems

Check certbot timer:

```text
systemctl status certbot.timer --no-pager
systemctl list-timers certbot.timer --no-pager
```

Run a staging renewal test:

```text
certbot renew --dry-run
```

The renewal uses the webroot under:

```text
/opt/pummelchen-swift/runtime/site/public
```
