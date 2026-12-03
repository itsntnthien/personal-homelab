# Personal Homelab Infrastructure

**Ubuntu server operations · Docker Compose · PostgreSQL · Redis · Tailscale · systemd**

An infrastructure portfolio by **Nguyễn Trần Ngọc Thiện**. This repository documents my personal home server and provides sanitized deployment examples for its main services: backend applications, Telegram bots, databases, monitoring, DNS filtering, and media hosting.

The live environment was inspected over SSH on **23 November 2026**. These files are a reconstructed, public-safe reference, not a backup or an exact export of the running host. Application source code, credentials, databases, media, and private network identifiers are not included.

[Hướng dẫn sử dụng repo bằng tiếng Việt](HUONG-DAN.md)

## What this project demonstrates

- Operating an Ubuntu Linux server and managing applications through SSH and systemd.
- Organizing services into Docker Compose projects with persistent storage and restart policies.
- Hosting PostgreSQL and Redis, and administering databases through CloudBeaver.
- Providing remote access through Tailscale and HTTPS proxying through Serve/Funnel.
- Running Uptime Kuma and a scheduled application health check alongside deployed services.

The homelab is an integration and operations project. Portainer, Uptime Kuma, AdGuard Home, and the other third-party services are upstream applications; this repository does not claim authorship of them.

## Architecture

```mermaid
flowchart LR
    Admin[Administrator] -->|SSH / Tailscale| Host[Ubuntu home server]
    Host --> Systemd[systemd applications]
    Systemd --> Backend[Spring Boot backend]
    Systemd --> Workers[Telegram and data workers]
    Host --> Docker[Docker / Compose]
    Docker --> Data[PostgreSQL / Redis]
    Docker --> Ops[Portainer / Homarr / Uptime Kuma]
    Docker --> Apps[Telegram webhook / CloudBeaver]
    Docker --> Media[Navidrome / AudioMuse]
    LAN[LAN clients] -->|DNS| DNS[AdGuard Home]
    Docker --> DNS
    Remote[Remote clients] --> HTTPS[Tailscale Serve / optional Funnel]
    HTTPS --> Apps
```

This is an overview of service responsibilities, not a claim that every component shares a network or that every application is exposed publicly.

## Repository map

| Path | Purpose |
| --- | --- |
| `stacks/backend-data` | PostgreSQL 16 + Redis 7, private container network |
| `stacks/scms-postgres` | PostgreSQL 17 for the SCMS application |
| `stacks/scms-cloudbeaver` | Database administration on the SCMS network |
| `stacks/monitoring` | Uptime Kuma |
| `stacks/portainer` | Docker administration |
| `stacks/homarr` | Service dashboard |
| `stacks/adguard` | DNS filtering, with explicit LAN binding |
| `stacks/navidrome` | Personal music server |
| `stacks/audiomuse` | AudioMuse web, worker, and PostgreSQL 15 |
| `stacks/telegram-bot` | Deployment contract for a separately built Node.js bot |
| `systemd` | Generic backend, worker, and health-check examples |
| `docs` | Setup, operations, evidence, and publication notes |

## Start with one service

Use a **separate Linux host or VM** with Docker Engine and the Compose plugin already installed. Do not apply these reconstructed files over an existing installation: project names, networks, volumes, and bindings deliberately differ from the original host.

```bash
cd stacks/monitoring
cp .env.example .env
docker compose config --quiet
docker compose up -d
docker compose ps
```

The example binds Uptime Kuma to server loopback. From your workstation, open an SSH tunnel:

```bash
ssh -L 3001:127.0.0.1:3001 YOUR_USER@YOUR_SERVER
```

Open `http://127.0.0.1:3001` on your workstation and create the administrator account. Monitor targets and notification channels are configured by the operator; no private monitoring database is shipped.

Read [Setup](docs/setup.md) before starting the remaining stacks, especially database dependencies, DNS port binding, and the bot image requirement.

## Evidence and validation

- The initial inspection found **15 running containers**: thirteen in 10 Compose projects and two standalone bridge containers.
- A later packaging snapshot also observed one additional standalone transport container. Counts are snapshots, not capacity or availability claims.
- The original host had been up for approximately 25 days; this is host uptime, not an application SLA.
- Public image references are pinned to digests read from the host's local Docker image metadata. Pull availability and cross-architecture compatibility were not tested.
- These templates were checked with Docker Compose's configuration parser. No containers were started, stopped, or replaced during packaging.

See [Observed environment](docs/observed-environment.md), [Validation](docs/validation.md), and [Operations](docs/operations.md) for exact checks and limitations.

## Portfolio summary

> Built and maintained a personal Ubuntu homelab hosting containerized databases, monitoring tools, and application services. Managed deployments with Docker Compose and systemd, persistent storage, restart policies, and remote access through SSH and Tailscale.

## Related projects

| Project | Source | Relationship to this portfolio |
| --- | --- | --- |
| Sports Center Management System | [Organization](https://github.com/SWP-SCMS) · [Java backend](https://github.com/SWP-SCMS/backend) · [Frontend](https://github.com/SWP-SCMS/frontend) | A related team project; a SCMS Spring Boot service was observed running on the home server. The deployed build was not matched to a Git commit. |
| AI Study Hub | [Organization](https://github.com/SWP-AI-Study-Hub) · [Public frontend](https://github.com/SWP-AI-Study-Hub/frontend) | A separate team project listed in my CV. Hosting on this server was not verified. |

Public repository links were checked on 23 November 2026. At that time, the AI Study Hub account exposed a frontend repository; no public backend repository was visible. These are team repositories, not claims of sole authorship. Telegram/trading source code is maintained separately and is not included here.
