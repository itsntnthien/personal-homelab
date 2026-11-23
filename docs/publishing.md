# Repository and CV link

GitHub repository: [itsntnthien/personal-homelab](https://github.com/itsntnthien/personal-homelab)

Description:

> Ubuntu homelab infrastructure with Docker Compose, PostgreSQL, Redis, Tailscale, systemd, and self-hosted monitoring.

Topics: `homelab`, `linux`, `docker-compose`, `self-hosted`, `postgresql`, `tailscale`, `systemd`.

To work on the repository locally:

```bash
git clone https://github.com/itsntnthien/personal-homelab.git
cd personal-homelab
# Edit the documentation or configuration you want to update.
git status --short
git add .
git diff --cached --stat
git diff --cached
git commit -m "docs: update homelab documentation"
git push
```

Run the push only after reviewing staged files. `.gitignore` is a guardrail, not a credential scanner. Do not add real `.env` files, private keys, tokens, dumps, runtime databases, service logs, device inventories, or unredacted screenshots. Git identity may need to be configured by you before committing.

No project license is selected automatically; choose one if you want to grant reuse rights to your own configuration and documentation. Third-party services retain their upstream licenses.

## CV entry

**Personal Homelab Infrastructure — Personal Project**

- Deployed and maintained containerized databases, monitoring, administration, and application services on an Ubuntu home server.
- Managed Docker Compose stacks with persistent storage and restart policies, and operated backend/bot services using systemd.
- Configured remote access using SSH and Tailscale, with HTTPS service proxying through Serve/Funnel.

Use `https://github.com/itsntnthien/personal-homelab` in the Homelab project entry of the CV. If using the measured count of 15 containers, describe it as the documented snapshot rather than a permanent total.
