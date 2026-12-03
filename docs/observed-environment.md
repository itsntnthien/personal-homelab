# Observed environment — 23 November 2026

Read-only inspection used SSH, Docker metadata, systemd properties, and selected local HTTP requests. No credentials or application database contents were exported.

## Host

- Ubuntu 26.04.1 LTS, x86-64; Intel Core i5-8500T with 6 logical CPUs.
- Approximately 7.1 GiB OS-visible RAM and a 238.5 GiB NVMe device.
- Approximately 25 days host uptime at the initial inspection.
- Docker Engine 29.9.2; Docker Compose v5.6.1 at packaging time.

## Deployment inventory

| Observed Compose project | Running services | Public reference |
| --- | --- | --- |
| backend-data | PostgreSQL 16, Redis 7 | stacks/backend-data |
| scms-postgres | PostgreSQL 17 | stacks/scms-postgres |
| scms-cloudbeaver | CloudBeaver | stacks/scms-cloudbeaver |
| monitoring | Uptime Kuma | stacks/monitoring |
| portainer | Portainer | stacks/portainer |
| homarr | Homarr | stacks/homarr |
| adguard | AdGuard Home | stacks/adguard |
| navidrome | Navidrome | stacks/navidrome |
| deployment | AudioMuse web/worker, PostgreSQL 15 | stacks/audiomuse |
| telegram-bot | Custom Node.js Telegram webhook service | stacks/telegram-bot; image not included |

The initial snapshot contained 13 Compose-managed containers plus two standalone cTrader bridge containers: **15 running containers**. An additional standalone transport container was observed during packaging, bringing that later snapshot to 16. Private trading bridge code, artifacts, credentials, and market data are outside this repository.

Running systemd services included a Spring Boot backend, Telegram signal workers, a market-data receiver, a news worker, an Open API stream, a user-level Telegram control bot, and an isolated signal evaluation process. A timer triggered a bot health check approximately every minute. Unit names and process descriptions alone do not establish application behavior or authorship.

Tailscale was online. Its Serve configuration included HTTPS proxying to local services and Funnel was enabled. Private hostnames, addresses, account identities, and device inventory are omitted.

## Observed checks

- No failed system-level systemd units at the initial inspection.
- All initial 15 containers used `unless-stopped`; the later additional transport used no restart policy.
- SCMS PostgreSQL and Uptime Kuma reported Docker health status `healthy`.
- Local HTTP requests to Uptime Kuma, Homarr, Navidrome, and CloudBeaver returned 200.
- Requests to the root paths of the Telegram webhook service and Spring Boot backend returned 404. This proves an HTTP response, not application failure or full functional health.
- The Open API stream had a nonzero restart count; no zero-downtime claim is made.
- Firewall status could not be read without sudo authentication. Backup/restore, bot delivery, API workflows, internet reachability, and load capacity were not tested.

## Deliberate differences in this repository

- Compose names and shared network names use a `portfolio-` prefix.
- Administration/web ports bind to loopback instead of copying broad live bindings.
- AdGuard uses explicit bridge port mappings instead of host networking; DHCP is excluded.
- Storage paths are replaced with project-scoped named volumes or an operator-supplied music directory.
- Passwords and identifiers are supplied through ignored `.env` files. No real values are included.
- Database health checks and generic systemd examples are provided as public reference configuration, not asserted to be identical to the live configuration.
- SCMS private initialization SQL, application binaries, and fine-grained database roles are not reproduced.
- Public images are pinned to digests observed locally; the custom bot image must be supplied separately.

## Service inventory checked on 3 December 2026

The M720Q was checked through systemd and Docker. The XAUUSD signal bot, Exness collector, Legacy engine, Rust shadow service, ChartDesk private workspace, Telegram control bot, and dashboard export and observation services were running. The BTCUSD signal service was inactive and its collector was failed. The USTEC observer was running in dry-run mode with an old candle checkpoint.

The host also ran Navidrome, AudioMuse and its worker, Homarr, AdGuard Home, Uptime Kuma, Portainer, the TradingView webhook, and the PostgreSQL, Redis and CloudBeaver services. The SCMS service used a JAR matching the local build artifact. Its source checkout was 192 commits behind the upstream main branch at the time of the check. The AudioMuse source checkout was 262 commits behind its upstream main branch. The container image carried no source revision label.
