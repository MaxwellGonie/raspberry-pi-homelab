# OS Install

## Overview
Flashed Raspberry Pi OS Lite onto the microSD card with everything preconfigured, so the Pi could be set up and managed headless over SSH with no monitor or keyboard.

## Details
| Setting | Value |
|---|---|
| OS | Raspberry Pi OS Lite (64-bit) |
| Tool | Raspberry Pi Imager 2.0 |
| Hostname | pihole |
| Network | WiFi (wlan0) |
| SSH | Enabled, public key authentication only |
| Key type | Ed25519, passphrase protected |

## Steps
1. Assembled the CanaKit case, heat sink and PWM fan (fan on the FAN header)
2. Generated an SSH key pair on my Windows laptop
   ```powershell
   ssh-keygen -t ed25519
   ```
3. Flashed Pi OS Lite in Raspberry Pi Imager and preconfigured the hostname, a non-default username, localisation, WiFi, and SSH with my public key
4. Booted the Pi and confirmed it joined the network
   ```powershell
   ping pihole.local
   ssh <user>@pihole.local
   ```
5. Fully patched the system and rebooted to load the new kernel
   ```bash
   sudo apt update && sudo apt full-upgrade -y
   sudo reboot
   ```

## Screenshots
**Imager settings summary before writing the card**

![Imager settings summary before writing the card](../screenshots/01-imager-summary.png)

**First login with the SSH key (source IP redacted)**

![First login with the SSH key (source IP redacted)](../screenshots/01-ssh-key-login.png)

## Issues and fixes
- **`Could not resolve hostname pihole.local` right after rebooting.** The Pi was still booting the new kernel. Waited, confirmed it was back with `ping pihole.local`, then reconnected. `ipconfig /flushdns` on Windows is the fallback if a stale lookup is cached.
