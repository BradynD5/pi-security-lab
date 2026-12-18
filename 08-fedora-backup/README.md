# 08 - Back up my Fedora PC to the Pi

The Pi 5 with a USB drive becomes an encrypted backup server for my main Fedora computer. Fedora runs **Pika Backup** (a GUI for BorgBackup) on a schedule, and the Pi stores the Borg repository. It works at home over the LAN and from college over WireGuard.

Host-level work, not Docker. Nothing here is exposed to the internet: SSH to the Pi is already limited to the LAN and VPN subnet by the UFW rules in [`01-hardening`](../01-hardening/).

```
Fedora PC ──SSH (LAN or WireGuard)──> Pi 5 ── /srv/backup (USB drive, ext4)
  Pika Backup (Borg client)              borg serve, locked to one repo
  Snapper (local Btrfs snapshots)
```

**Security angle for the writeup:** encrypted at rest with a passphrase only I know, a dedicated `borg` user whose SSH key can only run `borg serve` on one folder, and optional append-only mode so a compromised laptop can't wipe its own backups.

## Checklist
- [x] 1. Prepare the USB drive on the Pi
- [x] 2. Create a locked-down `borg` user on the Pi
- [x] 3. Install Pika Backup on Fedora and connect it to the Pi
- [x] 4. First backup, then schedule and pruning
- [x] 5. Test a restore (a backup isn't real until you've restored from it)
- [ ] 6. Turn on Snapper snapshots on Fedora (local rollback)
- [ ] 7. Optional: append-only mode, ntfy alert if backups stop

---

## 1. Prepare the USB drive on the Pi
Use a drive bigger than the data on the Fedora PC (Borg dedupes and compresses, but leave room for history). **Formatting erases the drive, so check the device name twice.**

```bash
lsblk -f                                  # find the USB drive, e.g. /dev/sda
sudo mkfs.ext4 -L backup /dev/sda1        # ERASES the partition; create one first with fdisk if needed
sudo mkdir -p /srv/backup
sudo blkid /dev/sda1                      # copy the UUID
echo 'UUID=<uuid-here> /srv/backup ext4 defaults,noatime,nofail 0 2' | sudo tee -a /etc/fstab
sudo mount -a && df -h /srv/backup
```
`nofail` lets the Pi still boot if the drive is unplugged.

## 2. Create a locked-down `borg` user on the Pi
```bash
sudo apt update && sudo apt install borgbackup
borg --version                            # keep both ends on Borg 1.x (Borg 2 repos are not compatible)

sudo adduser --disabled-password --gecos "" borg
sudo mkdir -p /srv/backup/fedora
sudo chown -R borg:borg /srv/backup/fedora
sudo -u borg mkdir -p -m 700 /home/borg/.ssh
```

On **Fedora**, make a key just for backups:
```bash
ssh-keygen -t ed25519 -f ~/.ssh/pi_backup -C "fedora-backup"
cat ~/.ssh/pi_backup.pub
```

Back on the **Pi**, add that key with a forced command so it can only run Borg against the one folder:
```bash
sudo -u borg nano /home/borg/.ssh/authorized_keys
```
```
command="borg serve --restrict-to-path /srv/backup/fedora",restrict ssh-ed25519 AAAA...your-key... fedora-backup
```
```bash
sudo chmod 600 /home/borg/.ssh/authorized_keys
sudo chown borg:borg /home/borg/.ssh/authorized_keys
```
If `sshd_config` has an `AllowUsers` line from the hardening step, add `borg` to it and run `sudo systemctl reload ssh`.

On **Fedora**, add a host alias in `~/.ssh/config` so Pika can use the key:
```
Host pi-backup
    HostName 192.168.1.50      # Pi's LAN IP; use its WireGuard IP (e.g. 10.13.13.1) when away
    User borg
    IdentityFile ~/.ssh/pi_backup
    IdentitiesOnly yes
```
Test it: `ssh pi-backup` should fail with a Borg message instead of a shell. That means the lock-down works.

## 3. Install Pika Backup on Fedora
```bash
flatpak install flathub org.gnome.World.PikaBackup
# or: sudo dnf install pika-backup
```
Open Pika Backup, choose **Set Up Backup > Create new repository > Remote location**, and enter:
```
ssh://pi-backup/srv/backup/fedora/repo
```
- Pick **encryption on** and a strong passphrase. Save it in your password manager. **Without it the backups can't be restored.**
- Included: your home folder. Exclude caches, `~/Downloads` if you don't care about it, and big VM images unless you want them.

## 4. First backup, schedule and pruning
- Run the first backup at home on the LAN; it's the slow one.
- **Schedule** tab: daily, and leave "back up on battery" off if it's a laptop.
- Turn on **Delete old archives** (e.g. keep 7 daily, 4 weekly, 6 monthly).
- Check space on the Pi now and then: `df -h /srv/backup`.

## 5. Test a restore
In Pika, open **Archives**, browse a recent one, and copy a file back out. Note how long it took and put a screenshot in `docs/screenshots/`. Optionally do a bigger test: restore a whole folder to `/tmp` and compare with `diff -r`.

## 6. Snapper snapshots on Fedora (local rollback)
Fedora uses Btrfs, so snapshots are instant and let you undo a bad update. They live on the same disk, so they're **not** a backup on their own; the Pi copy is.
```bash
sudo dnf install snapper btrfs-assistant
sudo snapper -c root create-config /
sudo snapper -c root create -d "baseline"
```
Use **Btrfs Assistant** to browse, compare and restore snapshots, and to set the snapshot schedule and limits. Check current Fedora docs before setting up boot-into-snapshot, since that part changes between releases.

## 7. Optional extras
- **Append-only mode:** add `--append-only` to the `borg serve` command in `authorized_keys`. A hacked laptop then can't delete old backups. Trade-off: pruning from Pika won't free space until you compact the repo on the Pi yourself.
- **Alert if backups stop:** a small cron job on the Pi that checks the repo's newest file is less than 2 days old and posts to ntfy ([`07-ntfy-alerts`](../07-ntfy-alerts/)) if not.
- **Offsite copy later:** add a second Pika repo to a USB drive kept elsewhere or a cloud target, for the 3-2-1 rule.

## Results
| | Value |
|---|---|
| Data backed up | |
| Repo size on Pi after dedupe/compression | |
| First backup time (LAN) | |
| Restore test passed (date) | |
