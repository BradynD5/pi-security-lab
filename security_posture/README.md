🛡️ pi-security-lab

A hands-on home lab documenting how I harden a Raspberry Pi 5 (Raspberry Pi OS, Debian 13), one step at a time, and measure the result with Lynis.

Guides
#	Guide	Status
01	Pi hardening: SSH keys, fail2ban, UFW, auto-updates	🚧 In progress
What's covered so far
Lynis baseline audit
Key-only SSH, root login disabled
fail2ban for SSH brute-force protection
UFW firewall (default deny incoming)
Planned
WireGuard VPN
Restrict SSH to LAN/VPN only
Notes

All commands are run on the Pi unless a step says otherwise. Use at your own risk, and always keep a second SSH session open when changing SSH or firewall settings.