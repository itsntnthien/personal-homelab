# Validation — 23 November 2026

## Completed checks

- Parsed all **10 Compose files / 13 service definitions** with the actual Docker Compose v5.6.1 CLI on the Linux host, using stdin and sample environment values.
- Used `docker compose config --format json` with `/dev/null` as its env file and an isolated environment. No source files were copied to the server and no deployment commands were run.
- Confirmed configuration validation fails when the backend database password is absent.
- Checked every supplied service has an automatic restart policy; public image references contain a 64-character SHA-256 digest.
- Checked database services publish no host ports and web/admin bindings are loopback-only. AdGuard DNS is the explicit LAN-bound exception.
- Statically parsed systemd sections and checked service user, executable path form, and timer-to-service references.
- Checked relative Markdown document links and Git ignore rules for runtime environment files, secrets, and backup files.
- Scanned the packaged text for the inspected host's private identifiers, common private-key headers, and common Telegram/GitHub token patterns. No matches were found. Real secret values were never exported into these files.

Per-stack parser results are in [validation-results.json](validation-results.json).

## Reproduce Compose validation

On a Linux machine with Docker Compose, run from the repository root:

```bash
set -eu
for stack in stacks/*; do
  (
    cd "$stack"
    docker compose --env-file .env.example config --quiet
  )
done
```

This parses configurations using example values; it does not deploy containers, verify credentials, or validate images against a registry.

## Limits

The reconstructed stacks were **not launched**. No images were pulled and no application data was copied. The bot image is intentionally a placeholder. The example systemd files were checked structurally, not installed or executed with their application artifacts. Runtime paths, permissions, credentials, DNS binding, UI onboarding, and application integrations must be prepared on a separate host before deployment.

The private-value check is targeted, not an exhaustive guarantee. Review staged changes before publication, especially anything added after delivery. There is no claim of full security auditing, disaster recovery, application uptime SLA, or load testing.
