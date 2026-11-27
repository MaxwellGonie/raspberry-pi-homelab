# Raspberry Pi Home Lab
Hardened Raspberry Pi 5 running Pi-hole as a private DNS filtering server, delivered to my own devices anywhere through a Tailscale (WireGuard) mesh VPN. Built on a shared network with no router access and no impact on other users.

![Pi-hole dashboard](screenshots/03-pihole-dashboard.png)

## Goal
Block ads, trackers and known malicious domains on my phone and laptop at home and on the go, while practicing Linux administration, network services and security hardening.

## Constraint
I share a Spectrum network with roommates and have no admin access to the router. That rules out the usual Pi-hole setup (DHCP reservation plus DNS set on the router) and port forwarding for a VPN, and the build could not affect anyone else's connection.

## How it works
```mermaid
flowchart LR
    subgraph Tailnet["My Tailscale tailnet (WireGuard encrypted)"]
        Phone["iPhone"]
        Laptop["Windows laptop"]
        Pi["Raspberry Pi 5<br/>Pi-hole + UFW + fail2ban"]
    end
    Phone -- "DNS queries" --> Pi
    Laptop -- "DNS queries" --> Pi
    Pi -- "allowed queries (DNSSEC)" --> Quad9["Quad9 filtered DNS"]
    Phone -. "web traffic goes direct" .-> Internet["Internet"]
    Laptop -. "web traffic goes direct" .-> Internet
```
* Only DNS lookups go to the Pi. Web traffic goes straight from each device to the internet.
* Blocked domains get a null answer, so ads and trackers never load.
* Roommates' devices keep using the router's DNS and are not affected.

## Stack
| Item | Detail |
|---|---|
| Hardware | Raspberry Pi 5, 8 GB RAM (CanaKit kit, heat sink, PWM fan) |
| Storage | Samsung EVO Plus 128 GB microSD |
| OS | Raspberry Pi OS Lite 64 bit (Debian 13 Trixie), headless |
| DNS filtering | Pi-hole v6, StevenBlack Unified Hosts list |
| Upstream DNS | Quad9 (filtered, DNSSEC) |
| VPN | Tailscale (free Personal plan) |
| Security | Key only SSH, UFW, fail2ban, automatic updates |

## Documentation
1. [OS install](docs/01-os-install.md)
2. [Hardening](docs/02-hardening.md)
3. [Pi-hole](docs/03-pihole.md)
4. [Tailscale](docs/04-tailscale.md)
5. [Verification](docs/05-verification.md)
6. [Security decisions](docs/06-security-decisions.md)

## Skills
* Linux server administration over SSH
* SSH key authentication and SSH daemon hardening
* Host firewall with a default deny policy
* Intrusion prevention and automated patching
* DNS: upstream resolvers, DNSSEC, DNS sinkholing
* VPN and zero trust networking concepts

## Next steps
* Restrict DNS (port 53) to the Tailscale interface only
* Add Unbound as a local recursive resolver
* Add malware and phishing blocklists
* Learn Docker on the Pi with a monitoring stack (Uptime Kuma or Grafana)
* Back up the Pi-hole config with Teleporter

_All IP addresses, account names and passwords are redacted._
