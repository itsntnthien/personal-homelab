# Setup on a separate Linux host

## Common workflow

Each directory under `stacks/` is an independent Compose project. Run commands from that directory so `.env` is loaded correctly:

```bash
cp .env.example .env
chmod 600 .env
# Edit .env: replace every REPLACE_WITH value and example path/address.
docker compose config --quiet
docker compose up -d
docker compose ps
```

Generate database/webhook passwords with `openssl rand -hex 32`. Homarr also requires a 64-character hexadecimal encryption key; use the same command but generate a separate value. Compose verifies variables are present, not that sample values have been replaced. Never deploy the sample credentials.

Image references contain an immutable digest. To upgrade, choose and test a new image, update its reference, and record the change; changing a tag while retaining the old digest does not upgrade an image.

## Stacks and access

| Stack | Prerequisite / initialization | Default access |
| --- | --- | --- |
| backend-data | Set a unique database password | Docker network `portfolio-backend`; no host DB ports |
| scms-postgres | Set a different database password | Docker network `portfolio-scms`; no host DB ports |
| scms-cloudbeaver | Start scms-postgres first; set administrator password | Loopback HTTP 8978 |
| monitoring | Create an administrator and add monitors in the UI | Loopback HTTP 3001 |
| portainer | Complete local administrator setup immediately | Loopback HTTPS 9443 |
| homarr | Set the generated encryption key, then complete onboarding | Loopback HTTP 7575 |
| adguard | Choose a real LAN address and check port 53 availability | LAN TCP/UDP 53; loopback setup 3000, web 8081 |
| navidrome | Set an existing readable music directory; create administrator | Loopback HTTP 4533 |
| audiomuse | Set database credentials; configure media integration in its UI | Loopback HTTP 8001 |
| telegram-bot | Supply your separately built image and real bot credentials | Loopback HTTP 3002 |

For any loopback UI, use `ssh -L LOCAL_PORT:127.0.0.1:SERVER_PORT YOUR_USER@YOUR_SERVER`. Portainer uses HTTPS and may present its locally generated certificate. Its Docker socket mount grants powerful host access; keep the administration UI private.

### Database networking

CloudBeaver and SCMS PostgreSQL share the explicit `portfolio-scms` network. In CloudBeaver, add a PostgreSQL connection using host `postgres`, port `5432`, and the values configured in `stacks/scms-postgres/.env`.

A containerized backend can join that network. A backend running directly under systemd cannot resolve its Docker-only `postgres` hostname. For that case, explicitly add a loopback port mapping to the database stack (for example `127.0.0.1:15432:5432`) and point the backend to it. This optional mapping is not enabled by default.

PostgreSQL environment variables initialize a new empty data volume. Editing the password variable later does not rotate credentials in an existing database. Named volumes provide persistence, not backups.

Redis is reachable only by containers attached to `portfolio-backend`; it has no published host port. Only attach trusted application containers to this network.

### AdGuard Home

The observed host uses host networking. This public example instead uses bridge networking and explicit DNS port bindings, so it does not reproduce DHCP functionality. Set `DNS_BIND_IP` to the new server's LAN IP and inspect existing listeners with `ss -lntu` before starting. Do not stop the host resolver blindly.

During onboarding, set the container web interface to port **80**, DNS to port **53**, and listening interfaces to those appropriate for the container. Access the setup UI through an SSH tunnel on port 3000, then the normal UI through server port 8081. Configure router/client DNS manually only after verifying resolution. Router settings are not included.

### Node.js Telegram bot

The supplied Compose file matches the deployment contract observed on the host: a Node.js image with user `node`, an HTTP listener on container port 3002, and Telegram/webhook environment variables. It does not contain application code or a functioning demonstration bot. Supply a compatible image from your separate project; replace the `example/...` image reference before deployment. The application must listen on `0.0.0.0:3002` inside its container.

### Tailscale

Install and authenticate Tailscale separately. Its account state, device names, and access policies are not part of this repository. For private tailnet access to a prepared service:

```bash
tailscale serve --bg http://127.0.0.1:3001
tailscale serve status
```

This is a manual configuration change to run only on the intended host. Tailscale Funnel enables internet access and is not enabled by these examples. The original host had Funnel configured; publishing a webhook requires its own authentication and access review. Do not publish database or administration interfaces just to reproduce the original setup.

## systemd application examples

Files under `systemd/` are generic templates, not the original private units. They require a dedicated `homelab` service user, an application artifact under `/opt/homelab`, a writable application data directory, and a protected environment file under `/etc/homelab`.

1. Prepare your actual Java JAR or Python worker and its runtime/virtual environment.
2. Create the service user and directories; grant only the required permissions.
3. Copy and edit the relevant `.env.example` outside the repository, replacing sample values. Restrict it to the administrator/service account.
4. Review paths and writable directories in the selected unit. The backend example binds Spring Boot to loopback port 8080.
5. Copy only prepared units to `/etc/systemd/system/`, run `sudo systemd-analyze verify /etc/systemd/system/homelab-backend.service`, then `sudo systemctl daemon-reload` and `sudo systemctl enable --now homelab-backend.service`.

The health-check timer requires a real HTTP health endpoint that returns success only when the service is healthy. `/actuator/health` is a sample requiring Spring Boot Actuator; that endpoint was not verified on the live backend. Failed checks are visible in the systemd journal; this template does not send alerts or restart applications.
