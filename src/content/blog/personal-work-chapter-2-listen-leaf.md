---
title: 'My Personal Work — Chapter 2: Listen Leaf'
description: 'A self-hosted web audio player built with SvelteKit — browse, upload, and play my own music library from any browser.'
pubDate: 'Dec 13 2026'
---

**Listen Leaf** is a self-hosted web audio player I built with SvelteKit so I
can browse and play my own music library from any device without relying on a
third-party streaming service.

### Features
- Play/pause with keyboard and lock-screen media controls, seek bar, and
  volume control
- A file explorer to browse folders/subfolders of a configured music root
- Upload and delete audio files directly from the browser
- Mobile-friendly responsive layout with a collapsible file drawer
- Background playback that survives screen lock on Android Chrome and modern
  iOS Safari

### Stack
SvelteKit 2 (Svelte 5) + TypeScript + Tailwind CSS, running under Node via
`adapter-node`. It also integrates Google Gemini and Hugging Face inference
APIs plus a text-to-speech helper (`node-gtts`) for some experimental
features.

### Running in production
The app runs as a plain Node process (`node build`) on port 3000, and Apache
reverse-proxies `listentoleaf.com` to it. Source lives at
[github.com/Janardhana123ram/listen_leaf](https://github.com/Janardhana123ram/listen_leaf).
