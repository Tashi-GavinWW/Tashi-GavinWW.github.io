---
layout: page
title: Agentic Robotics Safety (LEASH)
description: Real-world safety benchmarking and lease-enforced harness for foundation-model robots
img: assets/img/publication_preview/leash.jpg
importance: 2
category: work
---

Closed-loop safety evaluation and runtime harness for foundation-model-driven robotic manipulation ([Project](https://zhuqinfeng1999.github.io/LEASH/) · [Paper](https://arxiv.org/abs/2611.14115) · [Code](https://github.com/zhuqinfeng1999/LEASH)).

- Built a real-world manipulation platform integrating a 6-DoF Dobot CR5V2 arm, an electric two-finger gripper, and dual Intel RealSense cameras
- Designed safety-critical manipulation scenarios for **RoboRisk-R** (13 real-world tasks across five risk categories, supporting 143 closed-loop evaluations)
- Enforces shared safety policies via task, action, and commit gates grounded in live camera observations
