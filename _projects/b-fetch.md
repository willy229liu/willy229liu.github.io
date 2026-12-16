---
layout: course-project
title: Revisiting B-Fetch
description: We tested three branch predictors on 105 traces. Better predictions barely improved CPU performance with B-Fetch.
category: Course Projects
importance: 2
course: ECE/CS 752
course_title: Advanced Computer Architecture I
team_size: 4
chart:
  caption: Gain in instructions per cycle (%)
  rows:
    - { label: Tournament, value: 2.62 }
    - { label: TAGE-SC-L, value: 2.59 }
    - { label: RUNLTS, value: 2.71 }
  context: Geometric mean gain over the same simulated core without prefetching. Only the predictor guiding B-Fetch changed. Higher is better.
resources:
  - { label: Read the team report, url: "https://github.com/Juice-zhi/ece752-bfetch/blob/main/report/main.pdf" }
  - { label: Code and experiments, url: "https://github.com/Juice-zhi/ece752-bfetch" }
---

B-Fetch follows the path a program is likely to take and loads data before the processor asks for it. We wanted to know whether a modern branch predictor could make this 2014 design more effective.

## How we isolated the predictor

Our team implemented B-Fetch in the CBP2025 simulator. We gave the processor perfect branch predictions so that changing predictors could affect performance only through the prefetcher.

I wrote and ran parameter sweeps that varied the confidence threshold, prediction table sizes, and available memory bandwidth. These tests let us check whether a predictor stopped looking ahead too early or ran into a hardware limit.

## Why accuracy wasn't enough

Compared with the tournament predictor, RUNLTS made **54% fewer prediction errors** along the lookahead path but issued only **6% more useful prefetches**. The filter rejected most candidates, and neighboring paths repeatedly requested the same data. We couldn't distinguish the three predictors' performance gains statistically.
