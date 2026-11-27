# Verification

## Overview
Checked every control and tested filtering end to end from off the home network.

## Checks
| Check | Result |
|---|---|
| `sshd -T` | `passwordauthentication no`, `permitrootlogin no` |
| Fresh SSH login | Key and passphrase only |
| `ufw status verbose` | Deny incoming; only 22, 53, 80, 443 allowed |
| `fail2ban-client status` | `sshd` jail active |
| Tailscale admin console | Pi, iPhone and laptop all online |
| Filtering test | Ad domains blocked from the iPhone on cellular |

## Full test from off the home network
1. Turned off WiFi on my iPhone so it was on cellular, with Tailscale connected
2. Browsed a few ad heavy sites
3. Pi-hole's Query Log showed lookups from the phone's Tailscale IP, with ad domains such as `googleads.g.doubleclick.net` and `static.doubleclick.net` blocked

## Screenshots
**Query Log showing ad domains blocked from my phone on cellular (client IPs redacted)**

![Query Log showing ad domains blocked from my phone on cellular (client IPs redacted)](../screenshots/05-query-log-blocked.png)

## Notes
* **`mask.icloud.com` shows as blocked.** That's iCloud Private Relay. Pi-hole blocks it by default because Private Relay would otherwise bypass DNS filtering on Apple devices. Expected behavior.
* **Not everything is blocked.** Ads served from the same domains as real content (Instagram, YouTube) can't be blocked at the DNS level without breaking the service.
