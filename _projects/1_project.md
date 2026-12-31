---
layout: page
title: Multi-View 3D Object Removal
description: Diffusion-based reconstruction-aware object removal for multi-view 3D scenes
img: assets/img/publication_preview/mv3d.jpg
importance: 1
category: work
---

Reconstruction-aware multi-view 3D object removal that learns continuous view-specific confidence distributions over independently inpainted views ([arXiv:2612.12569](https://arxiv.org/abs/2612.12569)).

- Combines 3D Gaussian Splatting reliability estimation, NeRF-based expert search, and conditional diffusion
- Constructs **CoRe-MV**, a 50-scene synthetic dataset for controlled multi-view 3D object removal
- Reduces Masked FID by **20.3%** and warping error by **20.5%** on average across three benchmarks against leading NeRF and 3DGS baselines
