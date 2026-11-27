# Tailscale

## Overview
Joined the Pi, my iPhone and my laptop to a Tailscale tailnet and set the Pi as the tailnet's DNS server. That delivers Pi-hole to my devices on any network, without router access or open ports, and without touching anyone else's devices.

## Devices
| Device | Role |
|---|---|
| pihole | DNS server for the tailnet, key expiry disabled |
| iPhone | Client |
| Windows laptop | Client |

## Steps
1. Installed Tailscale on the Pi and authenticated it. `--accept-dns=false` stops the Pi from routing its own lookups back to itself
   ```bash
   curl -fsSL https://tailscale.com/install.sh | sh
   sudo tailscale up --accept-dns=false
   tailscale ip -4
   ```
2. Allowed traffic from the Tailscale interface through the firewall
   ```bash
   sudo ufw allow in on tailscale0
   ```
3. Pi-hole: Settings → DNS → Interface settings → **Permit all origins**, so Pi-hole answers queries from Tailscale's 100.x addresses
4. Tailscale admin console: DNS → added the Pi's Tailscale IP as a custom global nameserver and turned on **Override DNS servers**
5. Installed Tailscale on my iPhone and laptop with the same account
6. Disabled key expiry for the Pi only, so the DNS server can't drop off the tailnet when its key expires. Personal devices keep normal expiry

## Screenshots
**Devices on the tailnet (accounts redacted)**

![Devices on the tailnet (accounts redacted)](../screenshots/04-tailscale-machines.png)

**Tailscale connected on my iPhone (account and IPs redacted)**

![Tailscale connected on my iPhone (account and IPs redacted)](../screenshots/04-tailscale-iphone.png)

## Issues and fixes
- **Tailscale console showed no machines after I signed in.** I had signed in on the website, not through the device's own auth link, so the Pi was never registered. Cancelled with `Ctrl+C`, reran `sudo tailscale up --accept-dns=false`, opened the exact link it printed, and approved the device.
