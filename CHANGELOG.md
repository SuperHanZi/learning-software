# 仓库级增量演进账本（CHANGELOG）

摘要：按时间倒序记录 `learning-software` 公开单仓每次版本发布的方法论演进、智能体技能更新与各开源软件动手教程入库记录。

> **版本规则**：遵循语义化版本控制（SemVer），发布日期统一采用北京时间（`YYYY-MM-DD`）。

## [v0.1.0] — 2026-12-21（北京时间）

- **仓库初始化**：
  - 建立单一公开仓库（Public Monorepo）`learning-software`，配置 Apache-2.0 许可证、[`README.md`](README.md) 总索引与 [`AGENTS.md`](AGENTS.md) 跨会话多子目录协作契约。
- **开源软件动手学习方法论固化（`methodology/` & `skills/`）**：
  - 发布 [`methodology/README.md`](methodology/README.md) `v0.1.0`：确立“文字与拓扑图主载、动手调参即习得、认知带宽守恒”三大公理，以及“带宽校准 → 四层一手事实探查 → 三步认知压缩 → 四级动手调参 → 沉淀演进”五步闭环。
  - 发布 [`methodology/bandwidth-profiler.md`](methodology/bandwidth-profiler.md) `v0.1.0`：定义前置 2–3 问认知带宽校准题库及 `P1–P4` 四类学习者画像裁剪矩阵。
  - 发布 [`methodology/tutorial-lab-template.md`](methodology/tutorial-lab-template.md) `v0.1.0`：固化单软件子目录结构、章节骨架与五要素动手调参实验单模板。
  - 发布 [`skills/learning-software/SKILL.md`](skills/learning-software/SKILL.md) `v0.1.0`：封装为智能体可直接调用的开源软件带学与教程生成技能。
- **软件学习教程入库与目录预留**：
  - **Magpie（`magpie/`）**：迁入经公开级脱敏与排版校验的 `magpie 0.1.6641` 18 章中文学习教程（含数据面路由组与控制面 Library 源码拆解）及左-中-右架构图（`SVG` / `PNG`）。
  - **Orca（`orca/`）**：建立独立子目录占位，供并行会话按统一规范提交 Orca 学习教程。
