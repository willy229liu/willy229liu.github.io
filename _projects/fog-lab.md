---
layout: course-project
title: Fog Lab
description: I built an interactive fog renderer and measured the cost of moving a 3D density grid to the GPU every frame.
category: Course Projects
importance: 3
course: ECE/CS 759
course_title: High Performance Computing for Applications in Engineering
team_size: 3
chart:
  caption: Median CUDA render call (ms) · 720 × 720
  rows:
    - { label: Upload each frame, value: 4.99 }
    - { label: Cached 32-bit, value: 2.41 }
    - { label: Cached 8-bit, value: 2.59 }
  context: NVIDIA RTX 4000 Ada on UW–Madison’s Euler cluster, 16 × 16 thread blocks, 256³ density grid. Times include the image copy back to the CPU but exclude the viewer. Lower is better.
resources:
  - { label: Viewer demo on GitHub, url: "https://github.com/willy229liu/ECE759-Project/blob/main/docs/fog-video.mp4" }
  - { label: Code and benchmarks, url: "https://github.com/willy229liu/ECE759-Project" }
---

To draw a pixel of fog, the renderer follows a ray through a 3D grid and accumulates light at each sample. Our team used the same scene and camera to compare a single CPU thread, OpenMP, and CUDA.

## A reference for every frame

I wrote the serial C++ renderer and the shared OpenGL viewer. I also built the validation and benchmark tools so we could compare linear RGB values before the viewer applied its display transform. OpenMP matched the reference exactly across the thread counts we tested.

## What made the GPU faster

Uploading the same density grid every frame took longer than the CUDA kernel itself. Keeping the grid on the GPU cut the median render call from **4.99 to 2.41 ms**.

I also tested an 8-bit grid. It used one quarter of the storage of the 32-bit version, but the render call took 2.59 ms. The smaller grid saved memory without improving frame time.
