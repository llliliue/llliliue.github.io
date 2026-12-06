---
title: "Ray tracing hatchetfish camouflage"
excerpt: "A MATLAB ray tracer for exploring how reflected sunlight and bioluminescence affect the appearance of deep-sea fish."
permalink: /portfolio/ray-tracer/
order: 9
thumbnail: /assets/project-covers/ray-tracer.webp
---

*Final project with Arthur Hu · Spring 2024*

What does a reflective fish look like to an observer swimming beneath it? Arthur Hu and I built a ray tracer in MATLAB to explore that question. We modeled fish after deep-sea hatchetfish, placed them procedurally in a scene, and simulated both sunlight reflecting off their scales and light emitted by the fish themselves.

We could move the camera and vary the number of rays per render. The side view below uses 100,000 rays. For the view looking up from underneath, we traced one million rays, which took about three hours in our MATLAB implementation.

![Side view of the modeled fish]({{ '/assets/projects/ray-tracer/side.jpg' | relative_url }})

![Fish rendered from below with one million rays]({{ '/assets/projects/ray-tracer/below.jpg' | relative_url }})

### Inside the simulation

<figure><img loading="lazy" src="{{ '/assets/projects/ray-tracer/placement.jpg' | relative_url }}" alt="Spatial arrangement of the fish models"><figcaption>Procedurally generated positions of the fish in the scene.</figcaption></figure>

<figure><img loading="lazy" src="{{ '/assets/projects/ray-tracer/rays.jpg' | relative_url }}" alt="Green ray paths reflecting off the fish models"><figcaption>Tracing individual reflections through the scene.</figcaption></figure>

Figures from our shared project, also shown in [Arthur Hu’s writeup](https://hu-tree.github.io/portfolio/ray-tracer/).
