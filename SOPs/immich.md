# <server-name>: Immich backup

This runbook covers the automated Immich backup to `<immich-backup-directory>`.

## Current configuration

| Item | Value |
|---|---|
| Immich application | `<immich-app-directory>` |
| Backup destination | `<immich-backup-directory>` |
| Backup script | `/usr/local/sbin/immich-backup` |
| Schedule | `/etc/cron.d/immich-backup` |
| Run time | Daily at 02:00 server time |
| Database dumps retained | Newest 7 |
| Library retention | One growing copy; deleted files are not removed |

The backup contains:

- a compressed PostgreSQL dump named `immich-db-YYYY-MM-DD.sql.gz`;
- a copy of the Immich upload/library files under `library-files/`;
- copies of `.env` and `docker-compose.yml`.

The destination is on `<backup-mount>`, which is currently a failing drive. Treat it as temporary storage and keep another copy on a healthy drive or elsewhere. The backup script requires `<backup-mount>` to be mounted and exits if it is not.

## Backup script

Create or replace `/usr/local/sbin/immich-backup`:

```bash
sudo tee /usr/local/sbin/immich-backup >/dev/null <<'EOF'
#!/bin/bash
set -euo pipefail
exec 9>/run/immich-backup.lock
flock -n 9 || exit 0
trap 'logger -t immich-backup "backup FAILED at line $LINENO"' ERR

APP=<immich-app-directory>
DEST=<immich-backup-directory>
KEEP=7

mountpoint -q <backup-mount> || { logger -t immich-backup "FAILED: scratch not mounted"; exit 1; }
cd "$APP"
SRC=$(grep '^UPLOAD_LOCATION=' .env | cut -d= -f2- | tr -d '"\r')
mkdir -p "$DEST"
chmod 700 "$DEST"

DUMP="$DEST/immich-db-$(date +%F).sql.gz"
docker exec immich_postgres pg_dumpall --clean --if-exists -U postgres | gzip > "$DUMP.tmp"
gzip -t "$DUMP.tmp"
mv "$DUMP.tmp" "$DUMP"

rsync -a "$SRC/" "$DEST/library-files/" || [ $? -eq 24 ]
cp .env docker-compose.yml "$DEST/"

ls -1 "$DEST"/immich-db-*.sql.gz | head -n -"$KEEP" | xargs -r rm --
logger -t immich-backup "backup OK"
EOF
sudo chmod 755 /usr/local/sbin/immich-backup
```

The script:

1. uses a lock file to prevent overlapping runs;
2. verifies that `<backup-mount>` is mounted;
3. reads the upload location from the Immich `.env` file;
4. dumps the PostgreSQL databases to a temporary file and validates the gzip archive;
5. syncs the upload/library files with `rsync`;
6. copies `.env` and `docker-compose.yml`;
7. deletes database dumps older than the newest seven; and
8. logs success or failure through `logger`.

The `rsync` step tolerates exit code 24, which can occur when a source file disappears while the copy is running.

## Schedule

Install the daily cron entry:

```bash
echo '0 2 * * * root /usr/local/sbin/immich-backup' | sudo tee /etc/cron.d/immich-backup
```

If a schedule entry already exists, inspect it before replacing it:

```bash
cat /etc/cron.d/immich-backup
```

## Run and verify

Run the backup manually:

```bash
sudo /usr/local/sbin/immich-backup && echo OK
```

Inspect the result:

```bash
sudo ls -lh <immich-backup-directory>
sudo gzip -t <immich-backup-directory>/immich-db-*.sql.gz
```

Confirm that the destination includes:

- one or more `immich-db-*.sql.gz` files;
- a `library-files/` directory; and
- copies of `.env` and `docker-compose.yml`.

Check a scheduled run:

```bash
sudo journalctl -t immich-backup --since "2 days ago"
```

The log should include `backup OK`.

## Retention behavior

The newest seven database dumps are kept. A run on a new day normally adds one dump and removes the oldest dump once more than seven exist.

The library is one growing copy, not seven daily copies. `rsync` adds or updates files without `--delete`, so files deleted from Immich remain in the backup. This can preserve accidentally deleted photos, but it also means the backup grows and does not automatically reclaim space from deleted files.

## Troubleshooting

### Script reports `command not found`

The script was not created or is not executable. Recreate it from the script section, then run:

```bash
sudo chmod 755 /usr/local/sbin/immich-backup
```

### Backup is slow or appears to hang

Open a second SSH session and inspect the active processes:

```bash
pgrep -af 'rsync|pg_dumpall'
df -h <backup-mount>
```

The first full sync can take a while. Wait while `rsync` or `pg_dumpall` remains active and disk usage is changing. To inspect disk growth over time:

```bash
df -h <backup-mount>
sleep 60
df -h <backup-mount>
```

Check for I/O errors:

```bash
sudo dmesg -T | grep -iE '<drive-device>|i/o error' | tail
```

If the destination drive reports I/O errors or stalls, stop the run and preserve existing backups elsewhere. Because `<backup-mount>` is on a known failing drive, do not assume it is a reliable final backup.

### `<backup-mount>` is not mounted

Confirm the mount:

```bash
findmnt <backup-mount>
```

Do not run the backup while the mount is absent. The script is designed to stop rather than accidentally write to the wrong filesystem.

### The schedule did not run

Check the cron service and schedule entry:

```bash
systemctl is-active cron
cat /etc/cron.d/immich-backup
sudo journalctl -t immich-backup --since today
```

If the schedule file is missing, recreate it from the Schedule section.

## Safety and maintenance

- Keep an additional copy of important photos on a healthy drive or another location.
- Check the scheduled log at least weekly.
- Check `<backup-mount>` and the backup destination for I/O errors and available space.
- Test restores periodically; a backup that has not been restored and verified is not fully proven.
- Because the destination drive is failing, do not delete older healthy backups until the new backup has completed and been verified.
