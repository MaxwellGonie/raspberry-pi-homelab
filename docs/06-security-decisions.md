# Security Decisions

## Overview
The choices I made and the tradeoffs behind them.

| Decision | Reasoning |
|---|---|
| Key only SSH, no root login | Removes password guessing as an attack path. Admin access requires a named user plus `sudo`. |
| Passphrase on the private key | A stolen key file still can't be used without the passphrase. |
| Default deny firewall | Least privilege on the network. A service that starts listening by accident isn't exposed. |
| Patch first, then automatic updates | No hardening a system with known vulnerabilities, and patches keep landing without me remembering. |
| No static IP | No router access for a DHCP reservation. Clients use the Pi's Tailscale IP, which never changes, and SSH uses `pihole.local` (mDNS), so a changing LAN IP breaks nothing. |
| "Permit all origins" in Pi-hole | Needed for Tailscale clients on 100.x. Dangerous on a server exposed to the internet (open resolver abuse for DDoS amplification), but the Pi sits behind the router's NAT with no port forwards, and Tailscale only admits my authenticated devices. |
| Tailscale instead of a VPN through port forwarding | No router access needed, no inbound ports open to the internet, and access is tied to my identity. |
| Key expiry disabled on the Pi only | A server that silently drops off the tailnet would break DNS for every client. Phone and laptop keep normal expiry. |
| Quad9 filtered upstream | A second layer of blocking for malicious domains plus DNSSEC validation. |
| Pi-hole DHCP left off | Would conflict with the router and could disrupt the whole household. |
| Installer downloaded before running | Lets me inspect the script instead of piping unknown code straight into a root shell. |
