---
title: 'Chapter 8: Raspberry Pi, PG Wifi, and the DNS Problem'
description: 'Trying to self-host a Raspberry Pi behind paying-guest wifi, hitting a dead end with public DNS/CGNAT, and fixing it with Tailscale.'
pubDate: 'Dec 13 2026'
---

Not everything in this series is a cloud server — I also wanted to self-host
a Raspberry Pi from where I actually live: a paying-guest (PG) room on shared
wifi. The goal was simple: run it as my own little server and reach it from
anywhere. The DNS side of that turned out to be a dead end.

### The problem

PG/hostel wifi almost always sits behind **CGNAT** (Carrier-Grade NAT) or a
shared router you don't control. That means:

- The Pi never gets a real, stable public IP — only a private address behind
  one or more layers of NAT
- There's no way to port-forward, because you don't have admin access to the
  router doing the NATing
- A Dynamic DNS (DDNS) record can only ever point at *whatever public IP the
  DDNS client thinks it has* — which, behind CGNAT, is usually still a private
  or shared IP, not something the internet can actually route to

So no amount of fiddling with public DNS records was ever going to produce a
stable connection — the problem wasn't DNS, it was that there was no public,
routable address to point DNS *at* in the first place.

### The fix: flip the direction with Tailscale

Instead of trying to make the outside world reach *in* to the Pi, the fix is
to have the Pi reach *out* — Tailscale (a mesh VPN built on WireGuard) solves
exactly this NAT-traversal problem, for free, on the personal tier.

```bash
# On the Raspberry Pi
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
# -> prints a login URL; open it on any device with a browser to authorize
```

```bash
# On my Mac (or any other device I want to connect from)
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

Once both sides are authorized into the same tailnet, the Pi gets a stable
private address that works from anywhere, with no DNS record, no port
forwarding, and no dependency on any other server:

```bash
hostname -I
# 192.168.1.127 100.91.234.16 fd7a:115c:a1e0::f901:eaf6
#    ^ PG LAN       ^ Tailscale IPv4      ^ Tailscale IPv6
```

### Connecting

```bash
ssh janardhana@100.91.234.16
# or via Tailscale MagicDNS:
ssh janardhana@raspberrypi.tail5a07f6.ts.net
```

A couple of real gotchas hit along the way, worth noting for next time:
- The default Raspberry Pi OS **doesn't ship a `pi` user anymore** — it's
  whatever custom username you set during imaging (`janardhana`, in my case).
  `ssh pi@...` failing with "Permission denied" was just the wrong username,
  not a broken connection.
- To skip re-typing credentials every time, a `~/.ssh/config` entry pins the
  host, user, and key together:
```
Host pi
    HostName 100.91.234.16
    User janardhana
    IdentityFile ~/.ssh/id_rsa
```
  After that, it's just `ssh pi`.

### Why this matters

This directly validates the server-foundations work from
[Chapter 7](/blog/chapter-7-server-foundations/) — the same instinct to keep
infrastructure simple and dependency-free applies here too. Tailscale gives
the Pi a stable identity independent of the PG wifi's public IP *and*
independent of the Hetzner VPS used elsewhere in this series — no relay, no
extra server, just a direct, private connection between my own devices.
