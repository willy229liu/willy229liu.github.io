---
layout: about
title: About
permalink: /
subtitle: C++ / Unity Systems & Performance Engineering

profile:
  align: right
  image: my_photo.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Madison, WI</p>
    <p><a href="mailto:willy229.liu@gmail.com">willy229.liu@gmail.com</a></p>

selected_papers: false # includes a list of papers marked as "selected={true}"
social: false # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all news items in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all blog posts
---

I am a systems and performance-focused software engineer specializing in **C++ and Unity**. I have more than three years of experience building runtime systems, performance optimizations, and developer tools for **AFK Journey** at Lilith Games, an award-winning open-world mobile game used by millions of players.

I am currently an **M.S. student in Computer Science at the University of Wisconsin-Madison**, expected to graduate in May 2028. I earned my B.E. in Software Engineering from Nanjing University.

## Fall 2026 at UW–Madison

With Prof. Kevin Ponto, I developed [Monado-CAVE](/cv/#research), an extension to the Monado runtime that lets existing OpenXR applications run on a six-wall immersive display without code changes. I synchronized the six views so each wall uses the same head-tracking data for every frame.

I also worked on three [graduate course projects](/projects/#course-projects):

- [Fast Links, Slow Allreduce](/projects/gloo-allreduce/): My PyTorch communication hook cut median training step time by 25% in a single-connection test on a 10 Gbps link.
- [Revisiting B-Fetch](/projects/b-fetch/): Our team found that 54% fewer branch prediction errors led to just 6% more useful prefetches.
- [Fog Lab](/projects/fog-lab/): I built a C++ fog renderer and OpenGL viewer. Keeping the fog grid on the GPU cut median render time from 4.99 to 2.41 ms.

## Engineering focus

- C++ and Unity runtime systems for Windows, Android, and iOS
- Memory and CPU profiling, multithreading, cache-aware data structures, and virtual machine optimization
- Memory-mapped and asynchronous I/O, serialization, resource loading, and data pipelines
- Developer and content tools using C#, Lua, Python, FlatBuffers, Git, Perforce, and Jenkins

Explore my [CV](/cv/), [projects](/projects/), or [GitHub](https://github.com/willy229liu).
