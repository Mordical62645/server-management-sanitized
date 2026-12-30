# <server-name>: HTTPS certificates

This runbook covers the Tailscale HTTPS certificates used by Caddy and the Cockpit port configuration that sits behind Caddy.

## Current configuration

| Item | Value |
|---|---|
| Tailscale domain | `<tailscale-hostname>` |
| Certificate directory | `<certificate-directory>` |
| Caddy container | `caddy` |
| Caddy configuration | `/etc/caddy/Caddyfile` inside the container |
| Certificate files | `<domain>.crt` and `<domain>.key` |
| Weekly renewal job | `/etc/cron.weekly/tailscale-cert` |
| Cockpit backend | `127.0.0.1:9091` |
| Public Cockpit URL | `https://<tailscale-hostname>:9090` |

Caddy serves the Tailscale certificate from the host's `certs/` directory. When Caddy is configured with explicit certificate files, it will not automatically renew them; the weekly renewal job must replace the files and reload Caddy.

## Renew a certificate manually

Run these commands on `<server-name>`:

```bash
cd <certificate-directory>
sudo tailscale cert \
  --cert-file <tailscale-hostname>.crt \
  --key-file <tailscale-hostname>.key \
  <tailscale-hostname>
docker exec caddy caddy reload --config /etc/caddy/Caddyfile --force
```

The `--force` is required because reload should happen even if the Caddyfile has not changed.

## Weekly renewal job

Create or replace `/etc/cron.weekly/tailscale-cert`:

```bash
sudo tee /etc/cron.weekly/tailscale-cert >/dev/null <<'EOF'
#!/bin/sh
# Renew the Tailscale HTTPS certificate and reload Caddy
set -eu

DOMAIN=<tailscale-hostname>
CERT_DIR=<certificate-directory>
CONTAINER=caddy

tailscale cert \
  --cert-file "$CERT_DIR/$DOMAIN.crt" \
  --key-file "$CERT_DIR/$DOMAIN.key" \
  "$DOMAIN"

docker exec "$CONTAINER" caddy reload --config /etc/caddy/Caddyfile --force

logger -t tailscale-cert "renewal check OK for $DOMAIN"
EOF
sudo chmod 755 /etc/cron.weekly/tailscale-cert
```

The filename must not end in `.sh`; Debian's `run-parts` skips files containing dots.

Test the job immediately:

```bash
sudo /etc/cron.weekly/tailscale-cert && echo OK
```

Confirm that the weekly runner recognizes it:

```bash
sudo run-parts --test /etc/cron.weekly
```

The output should include `tailscale-cert`.

For another server or domain, change `DOMAIN`, `CERT_DIR`, and `CONTAINER` at the top of the script.

## Verify the live certificate

Check the certificate served on a Caddy HTTPS port:

```bash
echo | openssl s_client \
  -connect <tailscale-hostname>:2284 \
  -servername <tailscale-hostname> \
  2>/dev/null | openssl x509 -noout -issuer -dates
```

The issuer should be a Tailscale certificate authority, and `notAfter` should be a future date, normally roughly 90 days after issuance.

Check the renewal job log:

```bash
sudo journalctl -t tailscale-cert
```

## Cockpit through Caddy

Cockpit normally listens on port 9090, which conflicts with a Caddy block using 9090. The working setup moves Cockpit to a local-only HTTPS backend on port 9091 and lets Caddy provide the public HTTPS endpoint on 9090.

### Check port ownership

```bash
sudo ss -tlnp | grep -E ':909[01]\b'
```

Expected behavior:

- Caddy owns public port 9090;
- Cockpit listens only on `127.0.0.1:9091`.

### Move Cockpit to 9091

Create a Cockpit socket override:

```bash
sudo mkdir -p /etc/systemd/system/cockpit.socket.d
printf '[Socket]\nListenStream=\nListenStream=127.0.0.1:9091\n' |
  sudo tee /etc/systemd/system/cockpit.socket.d/listen.conf
sudo systemctl daemon-reload
sudo systemctl stop cockpit.socket cockpit.service
sudo systemctl start cockpit.socket
```

Allow the public proxied origin in `/etc/cockpit/cockpit.conf`:

```ini
[WebService]
Origins = https://<tailscale-hostname>:9090 wss://<tailscale-hostname>:9090
ProtocolHeader = X-Forwarded-Proto
```

The Caddy block for Cockpit should use HTTPS for the local backend:

```caddy
# Cockpit - server management
<tailscale-hostname>:9090 {
    tls /certs/<tailscale-hostname>.crt /certs/<tailscale-hostname>.key
    reverse_proxy https://localhost:9091 {
        transport http {
            tls_insecure_skip_verify
        }
    }
}
```

`tls_insecure_skip_verify` is acceptable for this local hop because Cockpit uses its self-signed certificate and the connection does not leave the server.

Apply the Cockpit and Caddy changes:

```bash
sudo systemctl restart cockpit.service
docker restart caddy
docker logs --tail 20 caddy
```

## Troubleshooting

### Browser says the site is not secure

Inspect Caddy and the certificate:

```bash
docker logs --tail 40 caddy
docker inspect -f '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{println}}{{end}}' caddy
docker exec caddy cat /etc/caddy/Caddyfile
echo | openssl s_client \
  -connect <tailscale-hostname>:2284 \
  -servername <tailscale-hostname> \
  2>/dev/null | openssl x509 -noout -issuer -dates
```

Remove any tokens or password hashes before sharing Caddyfile output.

Common causes:

- the certificate has expired;
- Caddy is serving an explicitly configured certificate that was not renewed;
- Caddy cannot reach the Tailscale socket or cannot obtain a certificate;
- another process, commonly Cockpit, is answering port 9090 with a self-signed certificate.

### Certificate is expired or renewed but the browser still sees the old one

Run the manual renewal commands, reload Caddy, and verify the served certificate again:

```bash
sudo /etc/cron.weekly/tailscale-cert
echo | openssl s_client \
  -connect <tailscale-hostname>:2284 \
  -servername <tailscale-hostname> \
  2>/dev/null | openssl x509 -noout -enddate
```

If the browser still displays the old certificate, close stale browser sessions or test in a private window. Browser HSTS and cached certificate state can also make a failed HTTPS state difficult to bypass.

### Port 9090 is answered by Cockpit instead of Caddy

Check port ownership:

```bash
sudo ss -tlnp | grep -E ':909[01]\b'
```

If Cockpit owns 9090, move it to `127.0.0.1:9091` using the Cockpit-through-Caddy steps above, then restart Cockpit and Caddy.

### Caddy returns 502

Check whether the target service is running. For example, for Immich:

```bash
cd ~/docker/immich-app
docker compose ps
```

A temporary 502 can occur while the target service is stopped or restarting.

## What changed for Cockpit

- Cockpit was moved from public port 9090 to local-only `127.0.0.1:9091`.
- Caddy was allowed to own public port 9090.
- Cockpit was configured to accept the public Caddy origin and forwarded protocol.
- Caddy was configured to proxy HTTPS to Cockpit's local backend.
- Cockpit and Caddy were restarted.

The resulting path is:

```text
browser -> Caddy (:9090, Tailscale certificate) -> Cockpit (:9091, local only)
```

