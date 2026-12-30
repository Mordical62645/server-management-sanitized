# <server-name>: monthly tasks

## Manual OS patching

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

## Update container images manually

Do not auto-update container images. Review the release notes and upgrade implications before changing an image, especially for Immich.

For each container or Compose application:

1. Review the project's release notes and migration instructions.
2. Check the current and available image versions.
3. Create a backup or snapshot where appropriate.
4. Update only after confirming the release is compatible with the current configuration.
5. Start or recreate the container/application and verify it is healthy.

Example checks and update commands for a Compose application:

```bash
cd ~/docker/<compose-app>
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail 50
```

Replace `<compose-app>` with the application directory. Review the application's release notes before running `docker compose pull`.

For a single container, use the container's repository-specific update procedure rather than applying a blind global update.

## Prune old container images

Only prune after the updated containers are running and verified:

```bash
docker image ls
docker image prune
```

Use `docker image prune -a` only when you have reviewed the image list and are sure unused tagged images are not needed:

```bash
docker image prune -a
```

Do not use `docker system prune -a` as part of a routine update unless you understand every resource it will remove.

## After maintenance

- [ ] Containers are `Up` and healthy where applicable.
- [ ] The application logs show no new errors.
- [ ] The OS update log and reboot state are checked.
- [ ] Container release notes were reviewed before updates.
- [ ] Old images were pruned only after successful verification.

