---
title: "Approximate convex decomposition"
excerpt: "Representing a mesh with fewer convex parts while preserving features for collision checking."
permalink: /portfolio/convex-decomposition/
order: 1
thumbnail: /assets/project-covers/convex-decomposition.svg
---

*MIT CSAIL · Distributed Robotics Laboratory · March 2025–present*

Working with Peter Werner and Prof. Daniela Rus, I co-developed a method that covers a visibility graph with cliques. I combined blue-noise samples, interior Steiner points, and surface-mesh points, then tested their contributions under fixed sampling budgets.

I built the original Python and Drake pipeline, including GPU-accelerated signed-distance fields in PyTorch/CUDA, mesh validation, and clique-cover refinement. I also proved a bound on how far the resulting hulls can extend outside the mesh under rolling-regularization assumptions.

In preliminary tests on 1,250 meshes, the method improved the median tradeoff between component count and Chamfer distance relative to V-HACD and CoACD at the tested settings. We are also exploring primitive-aware clique selection. A manuscript is in preparation.
