---
title: 'Chapter 9: Raspberry Pi as Infra-as-Code'
description: 'Turning the Pi fresh-install process into a reproducible runbook — cloud-init + a bring-up script instead of manual re-setup.'
pubDate: 'Dec 13 2026'
---

After getting the Pi reliably reachable via Tailscale
([Chapter 8](/blog/chapter-8-raspberry-pi-tailscale/)), the next question was
obvious: what happens if the SD card dies, or I want to wipe it and start
clean? Re-doing all of that by hand from memory is exactly the kind of thing
that should be a script instead.

### The goal

Go from a blank SD card to a fully working, Tailscale-connected,
SSH-hardened Raspberry Pi 5 in two steps:

1. Flash **Ubuntu Server 24.04 LTS (64-bit)**
2. Run one bring-up script

Everything lives as code in
[`Janardhana123ram/infrastructure`](https://github.com/Janardhana123ram/infrastructure)
under `raspberry-pi/`, instead of being tribal knowledge in my head.

### What the repo contains

- **`cloud-init/user-data`** — an Ubuntu Server cloud-init template that
  presets the hostname, username, and SSH public key, and (optionally, via a
  Tailscale auth key) brings up Tailscale and hardens SSH automatically on
  first boot — genuinely zero-touch if you're willing to generate a
  reusable Tailscale key ahead of time.
- **`scripts/setup.sh`** — an idempotent bash script that does the same
  work manually, for when I've already flashed the Imager's own advanced
  options and just need to run one command after first SSH login:
  - updates/upgrades the system
  - installs and brings up Tailscale
  - moves SSH to a non-default port, disables password auth, enables `ufw`
    with only SSH + the Tailscale interface allowed

```bash
curl -fsSL https://raw.githubusercontent.com/Janardhana123ram/infrastructure/main/raspberry-pi/scripts/setup.sh -o setup.sh
chmod +x setup.sh
sudo ./setup.sh
```

### Why this matters

This is the same philosophy as
[Chapter 7's server foundations](/blog/chapter-7-server-foundations/) and
the Zuul CI/CD tutorial in
[Chapter 5](/blog/chapter-5-zuul-cicd/) — don't just make something work
once, make it reproducible. A fresh Pi now takes under 15 minutes to get
back to a known-good state, with no manual SSH config fiddling or
re-discovering usernames and passwords from scratch.
