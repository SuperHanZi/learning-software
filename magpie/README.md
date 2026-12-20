# Magpie 动手学习教程（v0.1.6641）

摘要：基于 `magpie 0.1.6641` 一手命令行实测、官方文档与核心源码整理的 18 章中文动手教程，覆盖模型网关数据面（路由组、额度回落、记账）与多智能体能力控制面（Library 资源库）。

> **教程版本**：`v0.1.0`（对应软件版本：`magpie 0.1.6641`，发布日期：2026-12-21，北京时间）

---

## 文件导航

- **[完整教程正文：magpie-tutorial.md](magpie-tutorial.md)** — 18 章正文 + 四档安全分级 `CLI` 速查表
- **[全局架构矢量图：magpie-architecture.svg](magpie-architecture.svg)** / **[位图预览：magpie-architecture.png](magpie-architecture.png)**

![Magpie 全局架构拓扑图](magpie-architecture.png)

---

## 按认知带宽选读路线

对照 [`../methodology/bandwidth-profiler.md`](../methodology/bandwidth-profiler.md)，你可以按当下的时间预算与目标切入：

| 你的认知带宽画像 | 推荐阅读章节 | 核心动手动作 |
| :--- | :--- | :--- |
| **P1 · 15 分钟最小闭环快通** | 第 1、2、3、5、6 章 + 第 18 章速查表 | 跑 `magpie status` / `magpie ls` 只读探查 → 接入首个智能体 → 切换一次模型并记住 `disconnect` 还原命令 |
| **P2 · 60 分钟日常稳健调参** | 第 1–7 章 + 第 9–12 章 + 第 16、18 章 | 先 `magpie save <快照>` → 配置 Provider 与路由组策略 → 查 `quota` 与 `usage` → 对照排障表核验状态 |
| **P3 / P4 · 架构与源码深度穿透** | 通读全篇，重点精读 **第 8 章（Library 控制面源码拆解）** 与 **第 9 章（两层路由正交设计）** | 核对 `~/.config/magpie/library.json` 的 `Applied` 所有权账本与 `backups/` 机制，演练回落规则与多机共享边界 |
