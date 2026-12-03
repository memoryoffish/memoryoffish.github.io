---
title: ATAS：以世界状态为中心的智能体视频生成
layout: page
permalink: projects/atas/
description: ATAS：以世界状态为中心的智能体视频生成
count: false
comments: false
audio: false
---

\* 表示共同第一作者；† 表示通讯作者 {.pub-legend}

**Any Time, Any Space: A World-State-Centric Framework for Agentic Video Generation** *ICLR 2027 在审*{.pub-venue} {.pub-title}

Weijie Wang\*, Haomin Zhang\*, **Ye Li\***, Akide Liu, Zeyu Zhang, Haoyu Zhao, Yefei He, Donny Y. Chen, Feng Chen, and Bohan Zhuang† {.pub-authors}

[arXiv](https://arxiv.org/abs/2610.20571) [代码](https://github.com/ziplab/ATAS) [项目页](https://lhmd.top/atas/) [Hugging Face 当日论文第 2](https://huggingface.co/papers/2610.20571){.hot} {.pub-links}

![ATAS 方法总图：世界状态编译、视频生成与校验、场景记忆与事件记忆两段式记忆](/projects/atas-method.webp){width=1600 height=368 loading=lazy}

ATAS 方法总图：世界状态编译、视频生成与校验、场景记忆与事件记忆两段式记忆 {.fig-cap}

- **问题** 长片回到旧场景时会走样，镜头间缺少共享的空间坐标和世界时间（无法达到多视角重拍）。
- **做法** 用 3D 点云维持世界状态，同时 planner 使用显式的 event chain 来作为记录事件时间。
- **结果** 四个生成器上 ST-Bench 比最强基线高 **7.6–19.4%**，人工评测六项第一；Hugging Face 当日第 2。
- **我的工作** 共同第一作者，负责代码编写、实验数据与 demo 设计。
{.points}
