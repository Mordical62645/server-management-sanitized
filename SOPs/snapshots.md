# <server-name>: Timeshift snapshots

## Setup

| Item | Value |
|---|---|
| Config | `/etc/timeshift/timeshift.json` |
| Snapshot drive | `<snapshot-device>` (system drive), UUID `<snapshot-device-uuid>` |
| Kept | 7 daily, 4 weekly, 2 monthly |
| Automation | `/etc/cron.d/timeshift-hourly` |
| Excluded | `/home/<user>/**` |

Cron runs `timeshift --check --scripted` every hour. It only creates a snapshot when one is due, and removes scheduled ones beyond the limits. Manual snapshots stay until you delete them.

## Time rules

| Type | Tag | Created when | Kept | Covers about |
|---|---|---|---|---|
| Daily | D | The last daily is about 1 day old | 7 | 1 week |
| Weekly | W | The last weekly is about 1 week old | 4 | 1 month |
| Monthly | M | The last monthly is about 1 month old | 2 | 2 months |
| Manual | O | You run `--create` | Until you delete it | n/a |

- The check runs **every hour, on the hour** (`0 * * * *`), in server time.
- There is no fixed snapshot time. If the server was off, a due snapshot is taken at the next check.
- One snapshot can carry several tags (for example D and W).
- When a type goes over its limit, its oldest tag is dropped. A snapshot is deleted once it has no tags left.

## Commands

```bash
sudo timeshift --list                                   # show snapshots
sudo timeshift --check --scripted                       # run the schedule now
sudo timeshift --create --comments "before <change>"    # manual snapshot
sudo timeshift --delete --snapshot <name>               # delete one (permanent)
sudo timeshift --restore                                # interactive restore
```

A restore rolls back system files and reboots. Check which snapshot and target drive you pick.

## Recreate the schedule settings

```bash
sudo sed -i -E \
  -e 's/("schedule_(daily|weekly|monthly)" : )"[^"]*"/\1"true"/' \
  -e 's/("count_daily" : )"[^"]*"/\1"7"/' \
  -e 's/("count_weekly" : )"[^"]*"/\1"4"/' \
  -e 's/("count_monthly" : )"[^"]*"/\1"2"/' \
  /etc/timeshift/timeshift.json
```

## If snapshots stop

```bash
systemctl is-active cron
cat /etc/cron.d/timeshift-hourly
grep backup_device /etc/timeshift/timeshift.json
lsblk -f                                                # does that UUID still exist?
sudo timeshift --check --scripted
```

**History (2026-12-30):** snapshots had stopped because the configured drive UUID no longer existed after the drive migration. Pointed Timeshift at `<snapshot-device>`.

**Limits:** these snapshots won't survive a failure of the system drive, and they don't back up your home folder.
