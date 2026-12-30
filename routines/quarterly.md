# <server-name>: quarterly tasks

## Test a restore

An untested backup is only a hope. At least once a quarter, restore a backup to a separate test location or test environment and verify that it is usable.

1. Choose a recent backup and record its date and location.
2. Confirm that the source backup is readable and that its database archive passes gzip validation.
3. Restore into a non-production test location or isolated environment.
4. Verify the restored database and files before returning to production.
5. Record the test date, backup tested, result, and any problems found.

For the Immich backup, verify both the database dump and the library copy:

```bash
sudo ls -lh <immich-backup-directory>
sudo gzip -t <immich-backup-directory>/immich-db-*.sql.gz
sudo mkdir -p /tmp/immich-restore-test
sudo rsync -a <immich-backup-directory>/library-files/ /tmp/immich-restore-test/
sudo find /tmp/immich-restore-test -mindepth 1 -maxdepth 2 | head
```

The restore test should confirm that the destination is populated and that the expected files and database data can be opened. Restore the database dump into an isolated PostgreSQL test environment rather than the live Immich database. Do not use a restore test to overwrite the live Immich deployment.

- [ ] A recent backup was selected.
- [ ] The database archive passed gzip validation.
- [ ] The database and files were restored into a separate test location.
- [ ] The restored data was opened or checked successfully.
- [ ] The test result was recorded.
- [ ] Any restore problems were corrected before the next quarterly test.

