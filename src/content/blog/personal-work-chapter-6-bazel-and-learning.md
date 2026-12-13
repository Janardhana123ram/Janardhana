---
title: 'My Personal Work — Chapter 6: Bazel and Other Learning Experiments'
description: 'Working through Bazel build-system tutorials, Kubernetes, and other infrastructure topics as ongoing learning projects.'
pubDate: 'Dec 13 2026'
---

Not everything on the server is a deployed service — a good chunk of it is
reference material and tutorials I keep around while learning a new tool.

### Bazel
I cloned and worked through the official Bazel tutorials, covering C++, Java,
Go, Android, and frontend builds, plus the newer `bzlmod` module system and
custom build macros. Bazel's hermetic, reproducible build model is a big
shift from more ad-hoc build tooling, so having runnable examples locally made
it much easier to experiment with build rules and dependency graphs directly.

### Kubernetes and general infrastructure notes
Alongside Bazel, I keep a running set of notes and exercises on Kubernetes
and general Python infrastructure patterns, which feed back into how I
design and deploy the actual apps described in earlier chapters (Listen Leaf,
YourRadar API).

### Why it matters
These aren't throwaway exercises — the Docker/Podman container patterns I use
for the Zuul stack, and the deployment choices in YourRadar API, are directly
informed by working through these tutorials first. This chapter is really
the "how I learned the tools" companion to the "what I built" chapters
earlier in this series.
