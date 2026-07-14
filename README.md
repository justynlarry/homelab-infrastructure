# Homelab Infrastructure

Personal Proxmox homelab that also serves as the backbone for [Irin
Observability](https://www.irinobservability.com), a managed monitoring SaaS I
run. It's a working environment, not a demo — real backups, real monitoring,
real production traffic for the business alongside homelab experimentation.

## Overview

- **Proxmox VE cluster (3 nodes):** `pveBlack` (Lenovo ThinkCentre M710T),
  `pveRed` (Dell OptiPlex 3020), `pveGreen` (Dell Inspiron 3650).
- **Backups:** Proxmox Backup Server across the cluster — `pbsBlack` (VM on
  `pveBlack`, dedicated 1TB passthrough datastore) plus `pbsRed`/`pbsGreen`
  datastores, all on a `keep-last=7` prune policy.
- **NAS:** `nas01`, a Debian VM on `pveBlack` with a passthrough disk — Samba
  shares plus `restic` backup repositories for the workstations.
- **Monitoring:** `monitor-stack`, a Debian VM on `pveGreen` running the
  Prometheus/Grafana/Alertmanager stack in
  [metric-stack](https://github.com/justynlarry/metric-stack) — watches both
  the homelab and Irin's production servers.
- **Web hosting:** `mtg-webserver`, an Ubuntu VM on `pveBlack`, hosts a
  mortgage website and Irin's production site.
- **Dashboard/automation:** `heimdall`, an Ubuntu VM on `pveGreen` running
  Heimdall, Uptime Kuma, and Ansible control.
- **Irin dev/test:** `dev-test01`/`02`/`03` — Debian/Fedora/Debian VMs used as
  test servers for `irin-dev01`, running Docker containers and PostgreSQL for
  ongoing product work.

## Irin Observability production

Bare-metal, separate from the homelab cluster:

- `irin-svr01` / `irin-svr02` (Lenovo ThinkCentre M75s Gen 2, Ryzen 5 PRO
  4650G) — the production pair.
- `irin-dev01` (Toshiba Satellite S55T) — dev/staging, with LUKS full-disk
  encryption and Dropbear-in-initramfs for remote unlock.

## Workstations

- `ghost02` (Dell Inspiron 5491, Arch + KDE Plasma/Sway) — daily driver.
- A MacBook Pro A1502 being set up on Debian 13/KDE.
- `shadow` — jump box.

(Machine naming leans dark/spectral — ghost, shadow, and friends.)

## Network & access

The homelab and Irin's production hardware sit on separate segments behind
double NAT — homelab gear hangs off the ISP router directly, production
hardware sits behind a second NAT'd router for isolation. No ports are
forwarded anywhere. Everything public-facing goes out through Cloudflare
Tunnel + Cloudflare Access; internal administration runs over a Tailscale
mesh. Static addressing is templated through Ansible rather than hand-set.

## Automation

Day-to-day maintenance, bootstrapping, and health checks are handled by
Ansible — see [ansible-playbooks](https://github.com/justynlarry/ansible-playbooks).
General install/setup scripts (Docker, Kubernetes tooling, Tailscale, LAMP,
etc.) live in [automation_scripts](https://github.com/justynlarry/automation_scripts).

## Lessons learned

- **LVM** — from intimidating to foundational.
- **Network segmentation** — isolating production from homelab traffic with
  consumer-grade routers instead of a single flat network.
- **Cloudflare Tunnel** — DNS, HTTPS, and edge routing without opening a
  single inbound port.
- **Backups as a first-class citizen** — PBS + restic running on a schedule,
  not an afterthought.

You never understand a tool the first time. Rebuilding, breaking, and
documenting is what turns exposure into skill.

### Contact

- GitHub: [@justynlarry](https://github.com/justynlarry)
