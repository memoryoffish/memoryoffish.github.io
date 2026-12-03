---
title: Gen-RSI：借助世界代理实现视频生成模型的递归自改进
layout: page
permalink: projects/gen-rsi/
description: Gen-RSI：借助世界代理实现视频生成模型的递归自改进
count: false
comments: false
audio: false
---

**Gen-RSI: Recursive Self-Improvement of Video Generators through World Proxies** *ICLR 2027 在审*{.pub-venue} {.pub-title}

Ye Li 为学生二作；双盲审稿中，作者列表暂不公开 {.pub-authors}

[OpenReview](https://openreview.net/forum?id=noC2O6ZFgM) [项目页](https://gen-rsi.vmv.re/) {.pub-links}

![Gen-RSI 方法总图：基于 Blender 的世界知识、在学生访问状态上的 on-policy 蒸馏、蒸馏后的推理](/projects/gen-rsi-method.webp){width=1600 height=775 loading=lazy}

Gen-RSI 方法总图：基于 Blender 的世界知识、在学生访问状态上的 on-policy 蒸馏、蒸馏后的推理 {.fig-cap}

- **问题** 视频生成物理常出错（穿模、凭空消失、悬停），现成方法缺少纠正过程的监督。
- **做法** 把生成视频重建为 Blender 代理、经物理仿真修正，渲染结果作冻结 VACE 教师的条件，在学生自己的去噪状态上给出稠密修正（**on-policy 蒸馏**）。
- **结果** Wan2.1-14B 上 PhyGenBench **0.369→0.558**，VBench-2.0 物理项 **73.09%→80.00%**。
- **我的工作** 学生第二作者，负责后训练实现与实验。
{.points}
