---
title: 'Chapter 1: Overview'
description: 'An introduction to the self-hosted server where I build, break, and learn — webapps, self-hosted AI models, and CI/CD experiments.'
pubDate: 'Dec 13 2026'
---

Over the past year I've been running a small Ubuntu server as my personal lab —
part production host for real apps I use day to day, part sandbox for learning
new infrastructure tools. This series documents that work as a set of chapters,
one per project area:

1. **Overview** (this post)
2. [Listen Leaf — a self-hosted audio player](/blog/chapter-2-listen-leaf/)
3. [YourRadar API — inventory & checkout backend](/blog/chapter-3-yourradar-api/)
4. [Self-hosted AI with Ollama & Hugging Face](/blog/chapter-4-self-hosted-ai/)
5. [Learning CI/CD with Zuul](/blog/chapter-5-zuul-cicd/)
6. [Bazel and other learning experiments](/blog/chapter-6-bazel-and-learning/)
7. [Server foundations & hardening](/blog/chapter-7-server-foundations/)
8. [Self-hosted server (Raspberry Pi)](/blog/chapter-8-raspberry-pi-tailscale/)
9. [Raspberry Pi as infra-as-code](/blog/chapter-9-raspberry-pi-infra-as-code/)
10. [From Tailscale to Cloudflare Tunnel](/blog/chapter-10-cloudflare-tunnel/)

The server runs Ubuntu 24.04, mixes Docker and Podman for containers, uses PM2
and systemd for process management, and fronts everything with Apache as a
reverse proxy with Let's Encrypt TLS. Nothing here is enterprise-grade — it's a
record of real, hands-on tinkering: shipping small apps, running models
locally instead of paying for APIs, and working through CI/CD tooling I
wanted to understand better.
