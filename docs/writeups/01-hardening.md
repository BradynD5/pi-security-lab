# Pi hardening notes

Raspberry Pi 5, Raspberry Pi OS (Debian 13), user `piuser`, host `pi-lab`.

## Done

### 1. Update + Lynis baseline
```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install lynis -y
sudo lynis audit system
```
Check: write down the "Hardening index" at the end. Before score: **58**

### 2. Key-only SSH
On Fedora:
```bash
ssh-copy-id piuser@pi-lab
```
On the Pi, `sudo nano /etc/ssh/sshd_config.d/hardening.conf`:
```
PasswordAuthentication no
PermitRootLogin no
KbdInteractiveAuthentication no
```
```bash
sudo sshd -t && sudo systemctl restart ssh
```
Check: log in from a second terminal before closing the first.

### 3. fail2ban
```bash
sudo apt install fail2ban -y
sudo nano /etc/fail2ban/jail.local
```
```ini
[sshd]
enabled = true
backend = systemd
maxretry = 5
findtime = 10m
bantime = 1h
```
```bash
sudo systemctl enable --now fail2ban
sudo systemctl restart fail2ban
```
Check: `sudo fail2ban-client status sshd` shows the sshd jail and `Currently banned: 0`.
Tip: use nano for config files, not long pasted one-liners.

## In progress

### 4. UFW firewall
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 51820/udp
sudo ufw enable
```
What each rule does:
- `default deny incoming`: blocks everything coming into the Pi unless a rule allows it.
- `default allow outgoing`: the Pi can still reach the internet (updates, DNS, etc.).
- `allow 22/tcp`: lets SSH in, over both IPv4 and IPv6. Open to everyone for now, so limit it to LAN/VPN later.
- `allow 51820/udp`: opens the WireGuard VPN port, ready for the VPN step.
- `enable`: turns the firewall on and starts it at every boot.

Check: `sudo ufw status verbose` shows `Status: active` with 22/tcp and 51820/udp allowed.

## Next

### 5. Automatic updates
```bash
sudo apt install unattended-upgrades -y
sudo dpkg-reconfigure unattended-upgrades
```
Check: `systemctl status unattended-upgrades` shows active.

### 6. Re-run Lynis
```bash
sudo lynis audit system
```
Check: after score: **64** (up from 58)

## Harden later (Lynis suggestions)

From the Lynis re-run at 64. Easiest and safest first.

1. `sudo apt install apt-show-versions -y`: shows which packages have updates waiting. [PKGS-7394]
2. `sudo apt install debsums -y` then `sudo debsums -s`: checks installed files against known-good hashes. [PKGS-7370]
3. `sudo apt install needrestart -y`: after upgrades, tells you which services still run old libraries and need a restart. [DEB-0831]
4. `dpkg -l | grep '^rc'` then `sudo apt purge <package>`: removes leftover config from 1 old removed package. [PKGS-7346]
5. `sudo nano /etc/login.defs` and set `SHA_CRYPT_MIN_ROUNDS 5000` / `SHA_CRYPT_MAX_ROUNDS 10000`, then `sudo passwd piuser`: makes password hashes slower to crack. This clears the Lynis warning, but Debian 13 hashes with yescrypt by default, so the real knob is `YESCRYPT_COST_FACTOR`. New settings only apply after a password change. [AUTH-9230]
6. `sudo chage -M 365 piuser` (check with `sudo chage -l piuser`): sets a password expiry date. Do this last, since SSH is key-only but `sudo` still uses the password. [AUTH-9282]

Check: `sudo lynis audit system` again and note the new score.
