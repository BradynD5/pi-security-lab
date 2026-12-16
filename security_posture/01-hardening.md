01 · Pi Hardening

Hardening a fresh Raspberry Pi 5 step by step, measuring progress with Lynis.

	
Hardware	Raspberry Pi 5
OS	Raspberry Pi OS (Debian 13)
User / host	piuser @ pi-lab
Admin machine	Fedora (SSH client)
Lynis score	58 → 64
Progress
[x] 1. Update + Lynis baseline
[x] 2. Key-only SSH
[x] 3. fail2ban
[x] 4. UFW firewall
[x] 5. Automatic updates
[x] 6. Re-run Lynis
[ ] 7. Remaining Lynis suggestions (see Harden later)
1. Update + Lynis baseline

Bring the system fully up to date, then take a baseline audit so there is a number to improve on.

bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install lynis -y
sudo lynis audit system

[!NOTE] Write down the Hardening index printed at the end of the audit.

Baseline score: 58

2. Key-only SSH

Copy your public key to the Pi from the admin machine (Fedora):

bash
ssh-copy-id piuser@pi-lab

Then on the Pi, create the config file:

bash
sudo nano /etc/ssh/sshd_config.d/hardening.conf
PasswordAuthentication no
PermitRootLogin no
KbdInteractiveAuthentication no

Validate the config and restart SSH:

bash
sudo sshd -t && sudo systemctl restart ssh

[!WARNING] Log in from a second terminal before closing the first. If the config is wrong you can lock yourself out.

3. fail2ban

Bans IPs that repeatedly fail SSH logins.

bash
sudo apt install fail2ban -y
sudo nano /etc/fail2ban/jail.local
ini
[sshd]
enabled = true
backend = systemd
maxretry = 5
findtime = 10m
bantime = 1h
bash
sudo systemctl enable --now fail2ban
sudo systemctl restart fail2ban

Verify: sudo fail2ban-client status sshd shows the sshd jail and Currently banned: 0.

[!TIP] Use nano for config files rather than long pasted one-liners. It is easier to check what you wrote.

4. UFW firewall
bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 51820/udp
sudo ufw enable
Rule	What it does
default deny incoming	Blocks everything coming into the Pi unless a rule allows it.
default allow outgoing	The Pi can still reach the internet (updates, DNS, etc.).
allow 22/tcp	Lets SSH in over IPv4 and IPv6.
allow 51820/udp	Opens the WireGuard VPN port, ready for the VPN step.
enable	Turns the firewall on and starts it at every boot.

Verify: sudo ufw status verbose shows Status: active with 22/tcp and 51820/udp allowed.

[!IMPORTANT] SSH is currently open to everyone. Limit it to the LAN or VPN later.

5. Automatic updates
bash
sudo apt install unattended-upgrades -y
sudo dpkg-reconfigure unattended-upgrades

Verify: systemctl status unattended-upgrades shows active.

6. Re-run Lynis
bash
sudo lynis audit system
Before	After
58	64
Harden later (Lynis suggestions)

From the Lynis re-run at 64, easiest and safest first.

#	Command	What it does	Lynis ID
1	sudo apt install apt-show-versions -y	Shows which packages have updates waiting.	PKGS-7394
2	sudo apt install debsums -y then sudo debsums -s	Checks installed files against known-good hashes.	PKGS-7370
3	sudo apt install needrestart -y (skip if already installed)	After upgrades, shows which services still run old libraries and need a restart.	DEB-0831
4	dpkg -l | grep '^rc' then sudo apt purge <package>	Removes leftover config from 1 old removed package.	PKGS-7346
5	See below	Password hashing rounds.	AUTH-9230
6	sudo chage -M 365 piuser	Sets a password expiry date. Check with sudo chage -l piuser.	AUTH-9282

5. Password hashing rounds. Edit /etc/login.defs with sudo nano and set:

SHA_CRYPT_MIN_ROUNDS 5000
SHA_CRYPT_MAX_ROUNDS 10000

Then run sudo passwd piuser. New settings only apply after a password change.

[!NOTE] Debian 13 hashes passwords with yescrypt by default, so this mainly silences the Lynis warning. The setting that actually controls hashing strength is YESCRYPT_COST_FACTOR.

[!TIP] Do item 6 last. SSH is key-only, but sudo still uses your password, so an expired password would lock you out of admin tasks.

Verify: run sudo lynis audit system again and note the new score.