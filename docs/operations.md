# Operations

## Inspect without changing state

From a stack directory:

```bash
docker compose ps
docker compose logs --tail=100
docker compose config --quiet
docker stats --no-stream
```

On the host:

```bash
systemctl --failed
systemctl status homelab-backend.service
journalctl -u homelab-backend.service -n 100 --no-pager
systemctl list-timers --all
df -h
free -h
tailscale serve status
```

Logs and expanded `docker compose config` output can contain private data; use `--quiet` for validation and review logs before sharing.

## Monitoring

Deploying Uptime Kuma does not automatically create monitors. Add your chosen HTTP/TCP/DNS targets and notification channels through its UI. Within the Kuma container, `127.0.0.1` means that container, not the Linux host or other stacks. Use a routable host address, or deliberately connect monitoring to a selected Docker network and use service DNS names. Do not expose private services solely to make a monitor work.

## Restart and persistence

Compose services use `unless-stopped`. The example backend restarts on failure; the long-running worker restarts automatically. These policies do not prove high availability. Uptime of the host and health of an application are different measurements.

Data lives in named volumes except the read-only music library and the Portainer socket binding. Avoid `docker compose down -v` unless deleting that stack's data is intentional. A regular `docker compose down` retains named volumes. Never move existing production data into these example projects without a migration plan.

## Backup status

An application backup schedule and successful restore test were not verified. No backup success, disaster recovery, or CI/CD claim is made. Before relying on this setup, define database dumps and volume backups to a separate destination and test a restore on another instance. Backup archives must remain outside this public repository.
