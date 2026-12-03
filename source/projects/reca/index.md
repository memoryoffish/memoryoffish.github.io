---
title: ReCA：通过递归上下文分配实现多镜头长视频外推
layout: page
permalink: projects/reca/
description: ReCA：通过递归上下文分配实现多镜头长视频外推
count: false
comments: false
audio: false
---

**ReCA: Multi-Shot Long Video Extrapolation via Recursive Context Allocation** *arXiv 2026*{.pub-venue} {.pub-title}

Akide Liu, Jinbo Xing, Chaojie Mao, **Ye Li**, Zeyu Zhang, Yefei He, Weijie Wang, Zihan Wang, Yu Liu, Gholamreza Haffari, and Bohan Zhuang {.pub-authors}

[arXiv](https://arxiv.org/abs/2605.26525) [项目页](https://reca.vmv.re/) [展示仓库](https://github.com/memoryoffish/ReCA) {.pub-links}

![ReCA 方法总图：递归规划、叶子节点执行、并行与顺序执行逻辑、自适应状态更新](/projects/reca-method.webp){width=1600 height=874 loading=lazy}

ReCA 方法总图：递归规划、叶子节点执行、并行与顺序执行逻辑、自适应状态更新 {.fig-cap}

- **问题** 当时视频生成领域只存在单镜外推和多镜短镜头的现象，并无多镜头外推这一长视频生成概念。
- **做法** 提出多镜头外推概念并给出递归框架：拆成上下文有界的子问题，只在叶子调用冻结的短视频模型。
- **结果** 提出 MSVE-Bench 与 NB-Q；得分高出最强对比方法 8–16%，一致性提升 28–43%，提速 **3–4×**。
- **我的工作** 负责递归规划与上下文分配模块的实现与实验。
{.points}
