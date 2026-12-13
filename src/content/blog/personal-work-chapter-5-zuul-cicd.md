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

### Key commands

```bash
mkdir zuul_cicd && cd zuul_cicd/
git clone https://opendev.org/zuul/zuul
cd zuul/doc/source/examples/

sudo apt-get install podman podman-docker podman-compose -y
python3 -m venv .venv && source .venv/bin/activate
pip install git-review podman-compose

podman-compose -p zuul-tutorial up
sudo ufw allow 8080/tcp
sudo ufw allow 9000/tcp
sudo ufw reload
```

Debugging container networking between the scheduler, MySQL, Gerrit, and
Zookeeper was most of the real work:

```bash
docker exec -it zuul-tutorial_scheduler_1 bash
podman ps
podman network ls
podman inspect zuul-tutorial_mysql_1 | grep -A5 NetworkSettings
podman inspect examples_scheduler_1 | grep -A5 Networks

podman network disconnect examples_zuul examples_mysql_1
podman network connect --alias mysql examples_zuul examples_mysql_1
podman network connect --alias gerrit examples_zuul examples_gerrit_1
podman restart examples_scheduler_1 examples_web_1 examples_executor_1
podman logs -f examples_scheduler_1

podman rm -f examples_scheduler_1
podman run -d --name examples_scheduler_1 --network examples_zuul \
  --network-alias mysql --network-alias gerrit \
  -v ~/zuul_cicd/zuul/doc/source/examples/etc_zuul/zuul.conf:/etc/zuul/zuul.conf:Z \
  -v ~/zuul_cicd/zuul/doc/source/examples/etc_zuul/certs:/var/certs/certs:Z \
  quay.io/zuul-ci/zuul-scheduler:latest
```
