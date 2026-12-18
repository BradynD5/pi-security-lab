# Raspberry Pi 5 Home Security Lab

A home cyber lab running on a Raspberry Pi 5, reachable privately from anywhere over WireGuard. Every service runs in Docker and is managed from VS Code over Remote - SSH.

## Goals
- **Tunnel, don't expose.** Only the WireGuard port faces the internet. Everything else is reached over the VPN.
- **Defense in depth on a small budget:** hardening, DNS filtering, a honeypot, centralized logging, IDS, and phone alerts.
- **Document everything** as a portfolio piece: network diagram, configs, screenshots, and writeups of what I found.

## Architecture
See [`docs/network-diagram.md`](docs/network-diagram.md).

```
Internet ──UDP 51820──> Router ──> Pi 5 (WireGuard)
                                     ├── Pi-hole + Unbound (DNS for VPN clients)
                                     ├── Uptime Kuma (status)
                                     ├── Cowrie honeypot (only other exposed port)
                                     ├── Loki + Alloy + Grafana (SIEM)
                                     ├── Suricata (IDS, via mirrored switch port)
                                     └── ntfy (phone alerts)
```

## Build order
- [ ] 0. **WireGuard VPN server**: [`00-wireguard`](00-wireguard/)
- [ ] 1. **Harden the Pi**: key-only SSH, fail2ban, firewall, auto updates, Lynis before/after: [`01-hardening`](01-hardening/)
- [ ] 2. **Pi-hole + Unbound**, used as DNS by VPN clients: [`02-pihole-unbound`](02-pihole-unbound/)
- [ ] 3. **Uptime Kuma** status dashboard: [`03-uptime-kuma`](03-uptime-kuma/)
- [ ] 4. **Cowrie SSH honeypot**, isolated container on its own port: [`04-cowrie-honeypot`](04-cowrie-honeypot/)
- [ ] 5. **SIEM (Loki + Grafana, or Wazuh on the 8GB Pi)**: [`05-siem-loki-grafana`](05-siem-loki-grafana/)
- [ ] 6. **Suricata IDS** (needs a switch with port mirroring): [`06-suricata`](06-suricata/)
- [ ] 7. **Phone alerts with ntfy**: [`07-ntfy-alerts`](07-ntfy-alerts/)
- [ ] 8. **Back up my Fedora PC to the Pi** with Pika Backup (Borg) over SSH/WireGuard: [`08-fedora-backup`](08-fedora-backup/)

Optional later: Vaultwarden, and a vulnerable app lab (DVWA / Juice Shop) to attack over the VPN.

## Getting started on the Pi
```bash
# 1. Install Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER   # log out and back in

# 2. Clone this repo
git clone git@github.com:<your-username>/pi-security-lab.git
cd pi-security-lab

# 3. For each service, copy the env template, fill it in, and start it
cd 00-wireguard
cp .env.example .env && nano .env
docker compose up -d
```

## VS Code workflow
1. Set up SSH key auth to the Pi.
2. Install the **Remote - SSH** extension and connect to the Pi (over WireGuard when away from home).
3. Install the **Docker** extension to see containers, logs, and images.

## Secrets policy
Real values live only in each folder's `.env`, which is git-ignored. Only `.env.example` files with placeholders are committed. WireGuard keys and peer configs are never committed. Check `git status` before every push.

## Writeups
Findings, lessons, and screenshots go in [`docs/writeups`](docs/writeups/) and [`docs/screenshots`](docs/screenshots/).
