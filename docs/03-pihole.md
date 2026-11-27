# Pi-hole

## Overview
Installed Pi-hole v6 as a DNS sinkhole: it answers my devices' DNS lookups, returns a null answer for ad and tracker domains, and forwards everything else to an upstream resolver.

## Details
| Setting | Value |
|---|---|
| Version | Pi-hole v6 |
| Interface | wlan0 |
| Upstream DNS | Quad9 (filtered, DNSSEC) |
| Blocklist | StevenBlack Unified Hosts |
| Query logging | On, full visibility |
| DHCP server | Disabled |

## Steps
1. Downloaded the official installer and ran it, instead of piping it straight into bash
   ```bash
   wget -O basic-install.sh https://install.pi-hole.net
   sudo bash basic-install.sh
   ```
2. Chose `wlan0`, Quad9 (filtered, DNSSEC), the default blocklist, and query logging on
3. Replaced the generated admin password, since it had been displayed on screen
   ```bash
   sudo pihole setpassword
   ```
4. Logged into the dashboard at `http://pihole.local/admin`

## Why Quad9 (filtered, DNSSEC)
- Blocks known malware and phishing domains upstream, as a second layer behind Pi-hole's lists
- DNSSEC validates that DNS answers haven't been tampered with
- Skipped the ECS option so part of my IP address isn't passed to upstream servers

## Screenshots
**Pi-hole dashboard**

![Pi-hole dashboard](../screenshots/03-pihole-dashboard.png)

**Upstream DNS selection in the installer**

![Upstream DNS selection in the installer](../screenshots/03-pihole-upstream-dns.png)

**Top blocked domains**

![Top blocked domains](../screenshots/03-top-blocked-domains.png)

## Issues and fixes
- **Installer warned that a static IP is required.** A static IP matters when clients point at the Pi's LAN address, which could change. I can't set a DHCP reservation without router access, but my clients reach the Pi through its Tailscale IP, which never changes, so I continued on purpose rather than clicking past the warning.
- **"Wrong password" on the dashboard.** Terminal password prompts don't show input, and I had set the password twice. Reset it once more with `sudo pihole setpassword` and used the show-password toggle on the login page.
