# Hardening

## Overview
Locked down SSH, put a default deny firewall in front of the Pi, added brute force protection, and turned on automatic security updates before installing any services.

## Controls
| Control | Setting |
|---|---|
| SSH authentication | Key only (`PasswordAuthentication no`) |
| Root login | Disabled (`PermitRootLogin no`) |
| Firewall | UFW, deny incoming, allow outgoing |
| Allowed inbound | 22/tcp SSH, 53 DNS, 80/tcp and 443/tcp dashboard |
| Brute force protection | fail2ban, `sshd` jail |
| Patching | Automatic security updates, daily |

## Steps
1. Added a separate SSH hardening config file
   ```bash
   sudo nano /etc/ssh/sshd_config.d/hardening.conf
   ```
   ```
   PasswordAuthentication no
   PermitRootLogin no
   ```
2. Restarted SSH and confirmed the settings were active
   ```bash
   sudo systemctl restart ssh
   sudo sshd -T | grep -Ei "passwordauthentication|permitrootlogin"
   ```
3. Kept the original session open and tested a fresh login from a second terminal before closing it, so a bad config couldn't lock me out of a headless box
4. Installed and configured the firewall, allowing SSH before enabling it
   ```bash
   sudo apt install ufw fail2ban -y
   sudo ufw allow OpenSSH
   sudo ufw allow 53
   sudo ufw allow 80/tcp
   sudo ufw allow 443/tcp
   sudo ufw enable
   sudo ufw status verbose
   ```
5. Confirmed fail2ban was running and watching SSH
   ```bash
   sudo systemctl status fail2ban
   sudo fail2ban-client status
   ```
6. Enabled automatic security updates
   ```bash
   sudo apt install unattended-upgrades -y
   sudo dpkg-reconfigure -plow unattended-upgrades
   ```

## Screenshots
**SSH hardening settings confirmed**

![SSH hardening settings confirmed](../screenshots/02-sshd-hardening-check.png)

**UFW default deny rule set**

![UFW default deny rule set](../screenshots/02-ufw-status.png)

**fail2ban running**

![fail2ban running](../screenshots/02-fail2ban-status.png)

## Issues and fixes
* **`udw: command not found` while adding firewall rules.** Typos (`udw` instead of `ufw`). Reran the commands and verified the final rule set with `ufw status verbose` instead of assuming every rule applied.
