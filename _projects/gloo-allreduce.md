---
layout: course-project
title: Fast Links, Slow Allreduce
description: I built a PyTorch communication hook that cut training step time by 25% on a 10 Gbps testbed.
category: Course Projects
importance: 1
course: CS 740
course_title: Advanced Computer Networks
team_size: 2
chart:
  caption: Median training step (ms) · 10 Gbps
  rows:
    - { label: Gloo (1 TCP), value: 1150 }
    - { label: Pipeline (1 TCP), value: 864 }
    - { label: Gloo (2 TCP), value: 732 }
  context: Two workers on CloudLab c220g1, default host settings, 638 MB of gradients. Each row shows the median of 2–5 runs. Lower is better.
---

On a 10 Gbps link, a single TCP connection could move 9.4 Gbps in each direction. Why did PyTorch's Gloo backend manage only about 5.3 Gbps when two workers averaged their gradients?

## Where the time went

I traced the thread that queues each chunk of data. Gloo kept at most two 1 MB chunks in flight. When that thread woke up on a core running at a low clock speed, the link often sat idle while the thread queued the next chunk.

## What I built

I implemented a two-worker allreduce with configurable chunk sizes and pipeline depth, reused receive buffers, and integrated it into PyTorch DistributedDataParallel (DDP) as a communication hook. I tested it on two CloudLab systems, m510 and c220g1.

On c220g1, the 16 MB pipeline cut median step time from **1,150 to 864 ms** on one connection. Two standard Gloo connections were faster still. With a fixed CPU clock, the single-connection versions finished within 1 ms of each other, confirming how much the host settings mattered.
