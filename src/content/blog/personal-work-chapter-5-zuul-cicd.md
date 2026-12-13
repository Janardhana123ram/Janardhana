---
title: 'My Personal Work — Chapter 5: Learning CI/CD with Zuul'
description: 'Standing up a full Zuul CI/CD tutorial stack — Gerrit, Zookeeper, Nodepool, and the Zuul executor/scheduler/web services — to learn how OpenStack-style CI pipelines work.'
pubDate: 'Dec 13 2026'
---

To understand how large-scale, gated CI/CD systems work, I stood up the full
tutorial stack for [Zuul](https://zuul-ci.org/), the CI/CD system originally
built for OpenStack and still used by large open-source projects.

### The stack
Running as a set of containers (via Podman, with the Docker CLI as a
compatibility layer):

- **Gerrit** — code review system that Zuul gates changes through
- **Zookeeper** — coordination/state store for Zuul components
- **MariaDB** — backing database
- **Nodepool launcher** — manages ephemeral test nodes
- **Zuul executor** — runs the actual CI jobs/playbooks
- **Zuul web** — the web UI for pipeline status
- **Log server** — serves job logs over HTTP

This mirrors how real Zuul deployments are composed in production: Gerrit (or
GitHub) as the code review source, Zookeeper as the shared coordination layer,
and Nodepool dynamically providing test nodes for the executor to run jobs on.

### Why
Rather than just reading about gate pipelines, speculative testing, and
cross-project dependencies, I wanted to configure and operate a working
instance — including debugging the inevitable container networking and
service-ordering issues that come with a multi-service CI system.
