---
title: 'My Personal Work — Chapter 4: Self-Hosted AI'
description: 'Running small language models locally with Ollama and experimenting with model fine-tuning using Hugging Face Transformers.'
pubDate: 'Dec 13 2026'
---

Part of my goal with this server was to see how far I could go running AI
workloads myself instead of depending entirely on hosted APIs.

### Ollama
I run [Ollama](https://ollama.com) as a systemd service, serving models
locally on `127.0.0.1:11434`. Currently I keep `qwen2.5:0.5b` loaded — a small,
fast model that's cheap to run on a modest 4GB server and good enough for
lightweight local experiments and integrations (like feeding responses into
other projects such as Listen Leaf).

### Hugging Face fine-tuning experiments
Alongside inference, I've been learning the model *training* side using the
Hugging Face `transformers` and `datasets` libraries in an isolated Python
virtual environment. My main experiment so far fine-tunes `bert-base-uncased`
for sequence classification, using the GLUE (`mrpc`) and Rotten Tomatoes
datasets as practice data — working through tokenization, dataset loading,
and the training loop end to end.

This chapter is very much a "learning in public" one: the goal isn't a
polished product yet, it's building the muscle memory for running and
training models without relying on someone else's infrastructure.
