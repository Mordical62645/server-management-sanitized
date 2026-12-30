# <server-name>: daily tasks

Takes about 2 minutes.

```bash
docker ps -a --format "table {{.Names}}\t{{.Status}}"   # containers
systemctl --failed                                      # services
df -h / <backup-mount>                                    # disk space
```

- [ ] All containers are `Up` (and `healthy` where shown)
- [ ] No failed services
- [ ] Disks are under 85% full
- [ ] No drive warnings in Scrutiny: <scrutiny-url>

## OS patching (automatic, via unattended-upgrades)

```bash
sudo tail -n 20 /var/log/unattended-upgrades/unattended-upgrades.log
cat /run/reboot-required 2>/dev/null                    # output = reboot needed
```

- [ ] No errors in the patching log
- [ ] Reboot when convenient if one is needed

## Manual OS patching (monthly, or when a fix is urgent)

Covers what unattended-upgrades skips, including Docker and Tailscale.

```bash
sudo timeshift --create --comments "before manual patching"
sudo apt update
apt list --upgradable                                   # review first
sudo apt upgrade
sudo apt autoremove                                     # read the list before confirming
cat /run/reboot-required 2>/dev/null                    # output = reboot needed
```

Reboot if needed with `sudo reboot`, then run the daily checks again.

- A Docker upgrade restarts containers, so expect brief downtime.
- A Tailscale upgrade can drop your remote session, so run it inside `tmux`.
- If apt wants to **remove** packages you need, answer `n` and check why.

## Immich backup (daily at 02:00, to <immich-backup-directory>)

Script: `/usr/local/sbin/immich-backup` Â· Schedule: `/etc/cron.d/immich-backup`

Keeps the newest 7 database dumps. Photos are kept as one growing copy.

```bash
sudo journalctl -t immich-backup --since "2 days ago"   # expect "backup OK"
sudo /usr/local/sbin/immich-backup && echo OK           # run by hand
```

- [ ] Last night's log shows `backup OK`

First successful manual run: 2026-12-30.

If the schedule file is missing, recreate it:

```bash
echo '0 2 * * * root /usr/local/sbin/immich-backup' | sudo tee /etc/cron.d/immich-backup
```

If a run seems stuck, check from a second terminal:

```bash
pgrep -af 'rsync|pg_dumpall'                            # current step
sudo dmesg -T | grep -iE '<drive-device>|i/o error' | tail # drive errors
```

## If something is wrong

| Problem | First check |
|---|---|
| Container down or unhealthy | `docker logs --tail 50 <container>` |
| Failed service | `sudo journalctl -u <service> -n 50` |
| Disk nearly full | `docker system df` |
| Drive warning | Back up that drive's data and plan a replacement |

`<backup-mount>` is on a drive already known to be failing, so keep nothing important there.

