# learning-software · 认知带宽驱动的开源软件动手学习公开仓

摘要：固化“文字与拓扑图主载 + 四级动手调参闭环 + 2至3问认知带宽校准”的开源软件学习方法论，并按独立子目录持续沉淀 Magpie、Orca 等开源软件的一手实测动手教程。

> **当前仓库版本**：`v0.1.0`（正式发布日期：2026-12-21，北京时间）
> **仓库定位**：Single Public Monorepo（单一公开仓库），统一托管开源软件学习方法论、智能体带学技能以及各开源软件的独立动手学习教程。

---

## 为什么做这个仓库

现代 `OSS (Open-Source Software，开源软件)` 与智能体工具链迭代极快：文档常滞后于二进制版本，视频教程线性拖沓且无法检索或动手，直接啃全量手册又极易击穿人类的 `Cognitive Bandwidth（认知带宽）`。

本仓库把我们在真实工程中反复验证过的一套学习方法单列出来，固化为可复用的开源学习工具，并坚持三条硬约束：

1. **文字与拓扑图主载**：拒绝“用视频讲视频”，主教材必须可跳读、可检索、可复制执行、可做 `Diff (Difference Comparison，差异比对)`（视频仅作可选外部补充）。
2. **动手调参即学习**：把软件还原为可观测状态与可安全拨动的配置参数，沿着 `只读探查 → 快照兜底 → 单参微调 → 确定性回滚` 四级阶梯亲手训练。
3. **按认知带宽精准供给**：支持通过前置 **2–3 个短问题**校准新学习者的心智锚点、时间预算与实验环境边界，让不同认知带宽的人都能迅速拿到匹配密度的信息并上手。

---

## 方法论与软件教程总索引

| 模块 / 软件目录 | 当前版本 | 发布日期（北京时间） | 核心入口 | 说明 |
| :--- | :---: | :---: | :--- | :--- |
| **核心方法论** `methodology/` | `v0.1.0` | 2026-12-21 | [学习法主规范](methodology/README.md) · [2–3 问带宽校准器](methodology/bandwidth-profiler.md) · [教程与实验模板](methodology/tutorial-lab-template.md) | 四层一手事实探查、三步认知压缩、四级动手调参与认知带宽画像裁剪矩阵 |
| **智能体技能** `learning-software` | `v0.1.0` | 2026-12-21 | [SKILL.md](skills/learning-software/SKILL.md) | 供各智能体工作台直接加载的开源软件动手带学与教程生成技能 |
| **Magpie** `magpie/` | `v0.1.0` | 2026-12-21 | [导读](magpie/README.md) · [完整教程](magpie/magpie-tutorial.md) · [架构图](magpie/magpie-architecture.svg) | 基于 `magpie 0.1.6641` 实测与源码深潜的多智能体网关与资源库（Library）18 章教程 |
| **Orca** `orca/` | `待入库` | — | [目录入口](orca/README.md) | 独立预留目录，供 Orca 专项学习会话按同一方法论提交整套动手教程 |

---

## 目录结构

```text
learning-software/
├── README.md                              # 单仓总览、方法论摘要与软件教程版本索引
├── AGENTS.md                              # 跨会话智能体协作契约（目录隔离、术语、脱敏与发布规范）
├── CHANGELOG.md                           # 仓库级增量演进账本
├── LICENSE                                # Apache-2.0
├── methodology/                           # 独立单列的开源软件动手学习方法论（核心工具层）
│   ├── README.md                          # 《认知带宽驱动的开源软件动手学习法》主规范
│   ├── bandwidth-profiler.md              # 2–3 问认知带宽校准器与四类画像裁剪矩阵
│   └── tutorial-lab-template.md           # 单软件动手教程与五要素调参实验单标准模板
├── skills/
│   └── learning-software/SKILL.md         # 可复用的开源软件学习智能体技能定义
├── magpie/                                # Magpie 独立学习教程子目录
│   ├── README.md
│   ├── magpie-tutorial.md
│   ├── magpie-architecture.svg
│   └── magpie-architecture.png
└── orca/                                  # Orca 独立学习教程子目录（跨会话协作沉淀）
    └── README.md
```

---

## 如何使用这套工具学一款新软件

1. **自学者阅读已有教程**：进入对应软件子目录（如 [`magpie/`](magpie/README.md)），先按 `第 0 章` 的认知带宽分档选择 `15 分钟快通`、`60 分钟调参` 或 `架构源码穿透` 路线，边读边在终端跑只读探查与调参命令。
2. **带新学习者上手**：对照 [`bandwidth-profiler.md`](methodology/bandwidth-profiler.md) 先问 2–3 个问题确定对方的画像（`P1–P4`），再按对应密度供给章节与动手实验单。
3. **沉淀新开源软件教程**：在智能体会话中加载 [`skills/learning-software/SKILL.md`](skills/learning-software/SKILL.md)，按 [`tutorial-lab-template.md`](methodology/tutorial-lab-template.md) 在根目录下新建 `<software>/` 子目录完成一手探查、撰写与脱敏校验。

---

## 许可证

本仓库采用 [Apache License 2.0](LICENSE)。
