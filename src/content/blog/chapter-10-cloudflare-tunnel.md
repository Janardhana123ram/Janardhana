---
title: 'Chapter 10: From Tailscale to Cloudflare Tunnel'
description: 'Adding a second, fully public path to the Pi — a real domain, a Cloudflare Tunnel, and the gotcha that caused a websocket handshake failure.'
pubDate: 'Dec 18 2026'
---

[Chapter 8](/blog/chapter-8-raspberry-pi-tailscale/) solved reachability with
Tailscale, but Tailscale only connects *my own* devices to the Pi — it
doesn't make the Pi reachable by anything public. The next step was adding a
second, independent path: a real domain plus a Cloudflare Tunnel, so the Pi
is reachable by hostname from anywhere, without requiring Tailscale on the
connecting device.

### Picking a domain

The first attempt was a free `is-a.dev` subdomain. That turned out to be the
wrong tool for the job — `is-a.dev` is a reviewed registry for personal
*websites* (software-dev related, with a live preview link required), not a
free DNS registrar for arbitrary infrastructure targets like a bare SSH
CNAME. No website, no preview, no approval.

Bought `janardhana.fyi` instead, directly through **Cloudflare Registrar**
— flat $9.20/year, no nameserver dance (it's created already-active in the
Cloudflare account), and no renewal-price trap like some of the cheaper
promotional TLDs (`.fun`, `.online`, `.site`, `.space`, `.store` all jump
from a ~$5 first year to $25–42/year on renewal). Also avoided the
spam-associated cheap TLD cluster (`.bid`, `.date`, `.men`, `.party`,
`.stream`, `.trade`, `.win`, `.faith`, `.racing`, `.review`, `.science`,
`.webcam`) — many firewalls and security tools block these outright
regardless of price.

### Setting up the tunnel

On the Pi:
```bash
curl -L --output cloudflared.deb https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm64.deb
sudo dpkg -i cloudflared.deb

cloudflared tunnel login
cloudflared tunnel create pi-tunnel
```

Then a system-wide config and a CNAME record in Cloudflare DNS
(`pi.janardhana.fyi` → `<tunnel-id>.cfargotunnel.com`, proxied), running as
a systemd service:
```bash
sudo cloudflared service install
sudo systemctl enable --now cloudflared
```

### The gotcha: a stale hostname

The very first connection attempt failed with `websocket: bad handshake` —
confusing, because `cloudflared tunnel info` showed the tunnel as fully
connected with four active edge connections. The actual cause: the
`ingress.hostname` in `config.yml` still referenced `janardhana.is-a.dev`
from the abandoned first attempt, while the DNS record pointed traffic at
`pi.janardhana.fyi`. Cloudflare couldn't match the incoming hostname to any
ingress rule, so it silently fell through to the catch-all
`http_status:404` — which, for an SSH/websocket upgrade request, surfaces as
a handshake failure rather than a clear 404. Updating the hostname in
`config.yml` to match the real DNS record and restarting the service fixed
it immediately.

### Client side

```bash
brew install cloudflared
```
```
# ~/.ssh/config
Host pi.janardhana.fyi
    ProxyCommand cloudflared access ssh --hostname %h
    User janardhana
```
```bash
ssh pi.janardhana.fyi
```

### Where things stand

The Pi now has two independent remote-access paths — Tailscale
(`100.91.234.16`) and Cloudflare Tunnel (`pi.janardhana.fyi`) — neither
depending on the PG wifi's public IP, and neither depending on the other.
Moving to a nicer domain later (`.com`/`.dev`) needs no real "migration":
just add the new domain to Cloudflare, point the same CNAME at the same
tunnel, and update one line in `~/.ssh/config`.
