# 01 - Harden the Pi

Host-level work, not Docker. Run a Lynis audit before and after and record the scores.

Step-by-step log of what I actually did: [`docs/writeups/01-hardening.md`](../docs/writeups/01-hardening.md)

## Checklist
- [x] Baseline: `sudo apt install lynis && sudo lynis audit system` (save the hardening index)
- [x] SSH: key-only auth, no root login (see `sshd_config.example`)
- [x] fail2ban for SSH (see `jail.local.example`)
- [ ] (in progress) Firewall: UFW default deny inbound, allow 51820/udp, allow SSH only from LAN and VPN subnet
- [ ] Automatic security updates: `sudo apt install unattended-upgrades && sudo dpkg-reconfigure unattended-upgrades`
- [ ] Re-run Lynis and compare

| | Lynis hardening index |
|---|---|
| Before | |
| After | |

## UFW starter
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 51820/udp
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp   # LAN (adjust)
sudo ufw allow from 10.13.13.0/24 to any port 22 proto tcp    # VPN
sudo ufw enable
```
Note: Docker publishes ports by editing iptables directly and can bypass UFW. Bind internal services to the VPN/LAN IP (e.g. `10.13.13.1:3001:3001`) or use the `DOCKER-USER` chain.
