# <server-name>: weekly tasks

## Review system errors

```bash
sudo journalctl -p err --since "7 days ago"
```

Review the output for recurring or unexpected errors. Investigate any failures that do not have a clear explanation or a known harmless cause.

## Check certificate renewal

The Tailscale HTTPS certificate is renewed automatically by `/etc/cron.weekly/tailscale-cert`, and Caddy is reloaded after renewal.

```bash
sudo journalctl -t tailscale-cert --since "7 days ago"
sudo /etc/cron.weekly/tailscale-cert && echo OK
```

- [ ] The log shows a successful renewal or renewal check from the past week.
- [ ] Running the renewal job manually finishes with `OK`.
- [ ] The certificate expiry date is in the future.

Check the expiry date served by Caddy:

```bash
echo | openssl s_client \
  -connect <tailscale-hostname>:2284 \
  -servername <tailscale-hostname> \
  2>/dev/null | openssl x509 -noout -enddate
```

For setup, renewal, Cockpit/Caddy troubleshooting, and recovery steps, see [HTTPS certificates](./certifications.md).

