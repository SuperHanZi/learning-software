# Magpie 学习教程

摘要：基于 `magpie 0.1.6641` 一手命令行实测、官方文档与核心源码整理的 18 章动手学习指南，系统拆解多智能体模型网关数据面与 Library 资源库控制面的设计原理与调参方法。

> **教程版本**：`v0.1.0`（正式发布日期：2026-12-21，北京时间）
> **事实来源**：macOS `/Applications/magpie.app`（`0.1.6641`）的 `--help` 与只读实测（2026-12-19 ~ 12-20）+ 官方文档 `usemagpie.ai/docs/zh/routing-groups`、`docs/zh/intent`、`docs/zh/library` + 主仓库源码 `yetone/magpie:docs/subsystems/library.md`、`memory.md` 与 `internal/library/*.go`（2026-12-20 读取）。
> **版本提示**：早期版本（如 `0.1.1653`）的不少子命令已演进变化；**本教程以 `0.1.6641` 实测为准**。

---

## 0. 这份教程怎么用（按认知带宽选路线）

- **15 分钟最小闭环路线（快通画像 P1）**：看第 1–3 章建立空间坐标 → 按第 5–6 章接通第一个智能体并切一次模型 → 收藏第 18 章四档 `CLI (Command-Line Interface，命令行界面)` 速查表。
- **60 分钟稳健调参路线（日常工程画像 P2）**：读第 1–7 章 + 第 9–12 章 → 先用 `magpie save` 存一份快照，再亲手调路由组策略、查 `quota`/`usage` → 遇报错查第 16 章真实排障表。
- **架构与源码穿透路线（深潜画像 P3/P4）**：重点精读 **第 8 章（资源库 Library 控制面源码与 `Applied` 所有权账本）** 与 **第 9 章（两层路由正交拆分）**，再看第 13–15 章多机共享与同步机制。

章节总览：
- 第 1–4 章：全局认知（定位、核心概念、安装启动、四种界面）
- 第 5–8 章：日常操作与能力控制面（接智能体、换模型、Provider、资源库 Library）
- 第 9–12 章：数据面进阶（路由组、额度回落、记账、Profile 快照）
- 第 13–17 章：共享、守护、备份、真实排障与脱敏状态样本
- 第 18 章：四档安全分级 CLI 速查表

不确定命令怎么写时，随时加 `--help`，例如 `magpie group --help`、`magpie quota --help`。本教程的命令都以 `/Applications/magpie.app/Contents/MacOS/magpie` 为准，下文简写为 `magpie`（建议自己加个 alias 或软链到 PATH）。

---

## 1. Magpie 是什么

**一句话**（来自它自己的 `--help`）：

> `magpie — one place to pick every agent's model`
> 一个统一的地方，给每个 Agent 选模型。

它由两部分组成：

1. **本机 LLM 网关**：默认监听 `http://127.0.0.1:3425`，兼容 OpenAI Chat Completions / Responses、Anthropic Messages、Gemini 等协议；
2. **多 Agent 的「模型总开关」**：帮你改 Claude Code、Codex、OpenCode、Antigravity、Pi、OpenClaw 等十几个 agent 的配置，让它们都指向这个网关。

```mermaid
flowchart LR
  subgraph Agents["Agent 树 / 客户端"]
    direction TB
    Root["你的工作入口"]
    subgraph Coding["编码 Agent"]
      direction TB
      Claude["Claude Code"]
      Codex["Codex"]
      AGY["Antigravity CLI"]
      OpenCode["OpenCode"]
    end
    subgraph General["通用与自动化"]
      direction TB
      Pi["Pi"]
      Claw["OpenClaw"]
      Any["任意兼容客户端"]
    end
    Root --> Coding
    Root --> General
  end

  subgraph Gateway["Magpie 网关 · 统一模型总开关"]
    direction TB
    Entry["统一入口 · 127.0.0.1:3425 · OpenAI / Anthropic / Gemini"]
    Route["Routing 与 Routing Group · 规则 · 额度 · 回落 · 会话保持"]
    Ledger["用量与记账 · usage.jsonl · quota"]
    Entry --> Route
    Route --> Ledger
  end

  subgraph Pool["Provider / 模型池"]
    direction TB
    DS["DeepSeek · API Key · deepseek-v4-pro / flash"]
    GPT["ChatGPT · Codex 订阅 · GPT 系列"]
    Sub["Gemini / WorkBuddy · 订阅模型"]
    Remote["局域网另一台 Magpie · 远程模型与账号"]
    Group["虚拟模型入口 · group/id · auto/model · 多供应商组合"]
    DS -.-> Group
    GPT -.-> Group
    Sub -.-> Group
    Remote -.-> Group
  end

  Coding -->|"base_url + key"| Entry
  General -->|"base_url + key"| Entry
  Route -->|"按策略选择具体模型"| DS
  Route -->|"按策略选择具体模型"| GPT
  Route -->|"按策略选择具体模型"| Sub
  Route -->|"按策略选择具体模型"| Remote

  classDef agent fill:#182333,stroke:#55b6e8,color:#eef7ff
  classDef gateway fill:#193d4a,stroke:#6de0d0,color:#f4ffff,stroke-width:2px
  classDef provider fill:#29243c,stroke:#b48cff,color:#faf7ff
  classDef group fill:#3a2e1d,stroke:#ffc857,color:#fff8e7
  class Root,Claude,Codex,AGY,OpenCode,Pi,Claw,Any agent
  class Entry,Route,Ledger gateway
  class DS,GPT,Sub,Remote provider
  class Group group

  linkStyle default stroke:#71b7df,stroke-width:1.5px
```

> 也可以直接查看这张独立架构图：[magpie-architecture.svg](magpie-architecture.svg) · [magpie-architecture.png](magpie-architecture.png)

**它解决哪些问题？**

- 多个 agent 各自配置模型、key 散落 → 统一在 Magpie 配一次
- 同一个模型有多个供应商 / 多个账号 → 自动组成「路由组」，按策略挑选或故障转移
- 订阅额度分散在多个账号 → 统一看额度（`magpie quota`），自动切换
- 用量和花费看不清 → 按 agent、模型、账号、会话记账（`magpie usage`）
- 多台电脑想共用一套模型和 key → 局域网共享 / 远程 Magpie
- 一家供应商挂了 → 自动换下一个候选，agent 无感

---

## 2. 核心概念速览

| 概念 | 含义 |
|---|---|
| **provider（供应商）** | 一个上游来源。两类：API Key 型（如 deepseek、minimax、vllm）和订阅登录型（如 ChatGPT/codex、WorkBuddy、Gemini CLI）。 |
| **model id** | 模型的全局标识：`provider/model`，如 `deepseek/deepseek-v4-pro`。路由组是 `group/<id>`；自动发现的组是 `auto/<model>`。 |
| **account / key** | provider 下的一个凭据或账号。同一 provider 可以有多个（例如两个 minimax 账号）。 |
| **routing（路由方式）** | 一个**策略**：此刻把请求交给哪个候选。如额度优先、按顺序、轮流、按权重…… |
| **routing group（路由组）** | 一个**虚拟模型**：把多个 `provider/model`（甚至另一个组）打包成一个名字，agent 只看到 `group/<id>`。 |
| **stays（会话保持）** | 一段对话是否粘在同一个账号/Key 上：`auto / session / turn / off / strict`。 |
| **found group（自动组）** | 同一个模型被两个及以上 provider 提供时，Magpie 自动合成的 `auto/<model>`。 |
| **profile** | 所有 agent 设置的一套快照，可一键切换（`save` / `use`）。 |
| **gateway key** | 给其他电脑/客户端调用本机网关的 key；也用于限制模型、账号、额度、并发。 |
| **caller name（按名记账）** | 本机调用任意 key 都收；发 `Authorization: Bearer magpie-<app>`（或 `x-api-key`）才按 `<app>` 记账，否则按 `User-Agent` 首词记。 |
| **Library（资源库）** | 多 Agent 的能力控制面：把指令/记忆/MCP/技能/Hooks/环境变量/子智能体/斜杠命令/规则按各 Agent 原生格式写进文件；`Applied` 账本保证只撤自己写的。详见第 8 章。 |
| **Artifacts** | `magpie artifacts` 查看 Agent 通过 Magpie Artifacts 发布的页面。 |

---

## 3. 安装与启动

本机形态：App 位于 `/Applications/magpie.app`（`com.yetone.magpie`，版本 `0.1.6641`），CLI 是 App 内的同一个二进制：`/Applications/magpie.app/Contents/MacOS/magpie`。

```bash
MP=/Applications/magpie.app/Contents/MacOS/magpie
"$MP" --version          # magpie 0.1.6641
"$MP" --help             # 看全部命令
"$MP" status             # 谁在提供网关（角色、pid、监听地址）
"$MP" status --json      # 机器可读
"$MP" healthcheck        # 网关能应答则 exit 0
```

本机当前状态示例：

```
● magpie 0.1.6641 serves the gateway on [::]:3425 · app · pid <app-pid>
```

**启动方式（按需选一种）**

| 命令 | 说明 |
|---|---|
| `magpie` | 打开 App 窗口 + 菜单栏图标 |
| `magpie tray` | 只停在菜单栏 |
| `magpie panel` | 打开/关闭菜单栏图标的面板（本机快捷键 `Option+Cmd+M`） |
| `magpie tui [--gateway]` | 终端界面，和 App 同样的功能；`--gateway` 只做网关模式 |
| `magpie web [--addr host:port] [--lan] [--no-open] [--gateway] [--tls-cert <f> --tls-key <f>]` | 浏览器打开 App 页面（无桌面环境也能用） |
| `magpie serve [--web[=host:port]] [--tls-cert <f> --tls-key <f>]` | 只跑网关（App 内部也会跑它） |
| `magpie daemon install [--web] [--lan] [--addr host:port]` | 装成系统服务（macOS 用 launchd），开机/登录自启，挂了自动重启 |

**配置文件位置**：`~/.config/magpie/`（`settings.json`、`providers.json`、`profiles.json`、`usage.jsonl`、`gateway.json` 等）；缓存 `~/.cache/magpie`。用 `magpie data` 查看，用 `magpie data move <folder>` 迁移。

---

## 4. 四种使用界面

1. **App 窗口**：打开 Magpie 就是窗口 + 菜单栏。官方文档页面把主要页面称为右侧的 Routing 页（含「路由组」）等；本机实测 `magpie daemon status` 还会给出 web 页面地址（端口 3430）。
2. **菜单栏面板（`magpie panel`）**：快速看当前模型/额度/切模型。
3. **CLI**：本教程主线；所有功能都能在命令行完成。
4. **浏览器 Web 页（`magpie web`）**：
   - 每次启动会生成新 key，登录保持到本次结束；
   - 设 `MAGPIE_WEB_KEY`（16+ 字符，字母数字 `- . _ ~`）可固定 key，登录保持 400 天；
   - 反向代理后设 `MAGPIE_WEB_URL=https://<反代地址>` 会打印对应链接；
   - `--gateway`：网关模式，不显示 Agents/Sessions/Library；
   - `--tls-cert/--tls-key`：让页面和网关走 https。
5. **TUI（`magpie tui`）**：终端里的同款界面。

---

## 5. 接入第一个 Agent

先看 Magpie 检测到了谁、当前设置是什么：

```bash
magpie ls              # 列出检测到的 agent 及设置（含各自配置文件路径）
magpie <agent>         # 看某个 agent 的详细设置
```

输出形态示例（脱敏）：

```
  Codex             auto/deepseek-v4-pro · effort high          ~/.codex/config.toml
  Antigravity CLI   magpie/auto/deepseek-v4-pro · effort —     ~/.gemini/antigravity-cli/magpie-settings.json
  OpenCode          alibaba-coding-plan-cn/qwen3.7-plus        ~/.config/opencode/opencode.json
```

**接上 / 改设置**

```bash
magpie <agent> <model>            # 只改模型，例如 magpie codex auto/deepseek-v4-pro
magpie <agent> <field>            # 读其它字段，例如 magpie codex effort
magpie <agent> <field> <value>    # 改其它字段，例如 magpie codex effort high
magpie <agent> fast <provider/model> [on|off|ultra]
                                  # 让该模型走厂商的 fast / Ultrafast 模式
magpie visible [<agent> …]        # 控制某 agent 能看到哪些模型
```

**安全网：随时还原**

```bash
magpie <agent> disconnect         # 把 magpie 摘掉，恢复 agent 原来的设置
magpie <agent> default            # 已连接则断开，否则把模型重置为 agent 自带默认
magpie <agent> <field> default    # 单个字段恢复默认
```

> 小提示：有些 agent 配置里模型写作 `magpie/codex/gpt-6-astra`、`magpie/auto/minimax-m3` 这种带 `magpie/` 前缀的样子——那是 agent 侧写的 provider 前缀，实际都指向同一台 Magpie 网关。

想一次性看支持哪些 agent：`magpie agents`（列表很长，涵盖 claude、codex、gemini、opencode、zed、workbuddy、orca 等几十种）。如果某台电脑没装 Magpie，可以用 `magpie agent config <agent> --gateway <url> --key-env <NAME>` 打印它的配置片段。

---

## 6. 换模型与模型清单

```bash
magpie models                # 所有可选的 provider/model（含路由组）
magpie models <agent>        # 某个 agent 能看到的模型
magpie visible <agent>       # 调整可见性（family/provider/group 等）
magpie model name <provider/model> <name>     # 给模型起别名
magpie model efforts <provider/model> low,high,medium   # 推理档位
magpie model api <provider/model> auto        # 指定 API 协议
```

**结合路由组换模型**

```bash
magpie claude group/opus-anywhere      # 选一个组
magpie codex auto/deepseek-v4-pro      # 选一个自动组 / 模型
```

本节记住一句话即可：**agent 选什么模型，由 `magpie <agent> <model>` 决定；模型背后是谁在服务，由第 9 章的路由组决定。**

---

## 7. Provider 与订阅账号

### 7.1 查看与添加 Provider

```bash
magpie providers              # 列出所有 provider（名称、主机、key 状态、模型数、谁在用）
magpie presets                # Magpie 内置知道的厂商
magpie provider add <preset> <key>      # 例如 magpie provider add deepseek <key>
magpie provider add <name> k=v…         # 自定义供应商，如 url=… key=… models=…
magpie provider <id>                     # 看某个 provider 详情
magpie provider set <id> k=v…            # 改设置（routing=…、模型等）
magpie provider key <id>                 # 换 key
magpie provider models <id>              # 刷新/查看模型列表
magpie provider test <id>                # 测试连通性
magpie provider on <id> / off <id>       # 开关（界面上是切开关）
magpie provider fallback <id> <provider/model>…   # 额度用完/挂了时回落到哪
magpie provider rm <id>                  # 删除（危险）
```

`magpie providers` 里 `●` 表示启用，`○` 表示 `switched off`；后面还会显示谁在用它（如 `← Antigravity, OpenClaw`）。

### 7.2 订阅账号

```bash
magpie accounts                       # 所有订阅账号：额度已用多少、什么时候重置
magpie accounts add <agent>           # 再加一个 Claude / ChatGPT / Google 账号
magpie accounts switch <agent> <email|name>   # 给 agent 切换到另一个账号
magpie accounts refresh               # 手动刷新登录
magpie accounts alias <agent> <email> <name>  # 给账号起短名
```

几个容易混的概念：

- **`switch-only <codex|claude> [on|off]`**：只切换 agent 自己的登录，请求**不经过 Magpie 网关**直连厂商。
- **`auto-switch <codex|claude> [on|off]`**：配合 `switch-only`，当前账号额度低时自动换下一个。
- **`apart claude [on|off]`**：把每个 Claude 账号放在 Magpie 自己的目录里，不读取、不切换本机 Claude Code 的登录。
- **`accounts project <gemini|antigravity> <email> <project>`**：指定 Google Cloud 项目（Gemini / Antigravity 账号需要项目计费时用）。

> 本机实测的一个例子：`Claude Code is signed in but not offered: You removed it from magpie. · magpie provider add claude brings it back` —— 说明 Claude 订阅曾被人为移出 Magpie，想恢复跑 `magpie provider add claude`。

### 7.3 导入

```bash
magpie import <magpie://import?…链接>
```

---

## 8. 资源库（Library）：多 Agent 的能力控制面

> 一句话：模型网关回答「这一单的请求交给哪个模型」；**资源库回答「每个 Agent 能拿到哪些能力」**——指令、记忆、MCP 服务器、技能、Hooks、环境变量、子智能体、斜杠命令、规则，以及 RTK / billion-context / context-mode 这些增效插件。
> 本节基于官方文档 `usemagpie.ai/docs/zh/library`、设计文档 `docs/subsystems/library.md` / `memory.md` 与源码 `internal/library/*.go`、`internal/memory/store.go`（主仓库 `yetone/magpie`）。

### 8.1 先看全景：它在 Magpie 里占什么位置

Magpie 现在其实是**两个平面**：

| 平面 | 负责 | 典型入口 |
|---|---|---|
| **数据面（模型网关）** | 承接 `/v1/...` 请求，选择账号/模型，处理额度、回落、协议转换、计费 | `magpie providers`、`routing groups`、`quota`、`usage` |
| **控制面（资源库）** | 把同一套 Agent 能力按各家的原生格式写进配置文件；协调跨 Agent 记忆；提供共享的 MCP/技能路由 | `magpie library`、`magpie mcp`、`magpie artifacts` |

官方文档对资源库的定位很明确（意译）：**Magpie 不在 Agent 和这些内容之间加一层：什么时候使用某个技能、某个 MCP 工具或子智能体，由 Agent 自己决定。** Magpie 的工作是把资源用**那个 Agent 自己的文件和格式**写进它的目录，然后就不管了。

```mermaid
flowchart LR
  subgraph Lib["资源库（单一事实源）"]
    LJ["library.json · 配置与 Applied 写入账本"]
    LD["library/ · 指令文本 · 技能目录 · 插件副本"]
    MEM["memory/ · Markdown 记忆与 meta / journal"]
  end

  subgraph Adapter["按智能体原生格式落盘"]
    A1["Claude Code · CLAUDE.md · ~/.claude.json · skills"]
    A2["Codex · AGENTS.md · config.toml · hooks.json"]
    A3["Gemini CLI / OpenCode / Pi / Cursor 等"]
  end

  Lib --> Adapter
  Adapter --> AG["各智能体直接读取，无需运行时中间层"]

  GW["Magpie 网关（需共享运行时才介入） · /mcp/name · MCP router · Memory MCP · OAuth"] -.-> AG
```

你界面上的资源库侧栏正好对应这套结构：

- **所有智能体**：覆盖矩阵总览
- **指令** / **记忆** / **MCP 服务器** / **技能** / **Hooks** / **环境变量** / **子智能体（Subagents，界面标签作“子代理”）** / **斜杠命令** / **规则**
- **特定智能体**：Claude 插件、Pi 包
- **magpie**：RTK、billion-context、context-mode

### 8.2 数据模型：一个 library.json + 两个目录

源码 `internal/library/library.go` 里的 `Library` 结构就是 `library.json`：

```go
type Library struct {
    Instructions Instructions   // 指令集：可多组、命名、按 Agent 勾选、可指向外部文件
    MCP          []*Server      // MCP 服务器：command 或 URL
    Skills       []*Skill       // 技能：带 SKILL.md 的文件夹
    Projects     []*Project     // 项目级技能/MCP/插件作用域
    Hooks        []*Hook        // Hooks（#1790）
    Env          []*EnvVar      // 环境变量
    Subagents    []*Subagent    // 子智能体（#2283）
    Commands     []*Command     // 斜杠命令
    Rules        []*Rule        // 规则文件
    Plugins      []*Plugin      // Claude 插件 / Codex 插件 / Pi 包
    Applied      map[string]*Applied  // 关键：Magpie 上一次往每个 Agent 写了什么
    // 以及一堆「仅本机」的状态：SharedSkills / AutoUpdateSkills / SkillOwnWay /
    // MCPHub / SkillRouter / BorrowOn / Borrowed / RemoteAgents ...
}
```

几个落盘位置：

| 路径（`~/.config/magpie/` 下） | 内容 |
|---|---|
| `library.json` | 上面的结构：要做哪些资源、给哪些 Agent、以及 `Applied` 账本 |
| `library/instruction-sets/<id>.md` | 多组指令集的文本；也可以把某组指向用户自己的文件 |
| `library/skills/`、`library/plugins/` | 资源库自己的技能目录与插件副本 |
| `memory/`（设计文档） | 一条记忆一个 Markdown（YAML front matter + 正文）、`meta.json`、`index.json`、`journal.json` |
| `backups/` | 每次变更前被替换文件的备份，保留最近 30 次变更 |

**`Applied` 是整个设计的安全绳**。它不是简单地记“我写过整个文件”，而是细到条目：`Instructions bool + InstrHash`、`MCP []string`、`Skills []string`、`Hooks []HookEntry`、`Env []EnvEntry`、`Subagents` / `Commands` / `Rules`（按文件记 hash）、`ToolsOff` / `ToolRules` 等。删资源时，Magpie 只撤掉“账本里有、且文件里仍与当时写的一模一样”的那部分。

本机 `library.json` 当前非常干净（2026-12-20 快照）：

```json
{
  "instructions": { "agents": [], "sets": [{ "id": "default", "name": "", "on": true }], "each": true },
  "mcp": null,
  "skills": null
}
```

`~/.config/magpie/library/` 里也只有 `plugin-native.json`。也就是说资源库还没真正启用，MCP 服务器都是 Agent 自己的配置，Magpie 暂未接管。

### 8.3 核心设计原则（读源码后的总结）

#### 1）写原生文件，不做运行时中间层

指令是写在两行标记之间的：

```markdown
<!-- magpie:begin · written by magpie from its Library -->
…资源库里的指令…
<!-- magpie:end -->
```

标记以外的内容永远归用户。技能、MCP、Hooks、子智能体、命令、规则也是写进各自 Agent 的配置目录，用那个 Agent 自己能读的语法。这样 Agent 的启动、调用、缓存、权限都没被改变，Magpie 不产生额外延迟、也不成为单点瓶颈。

代价是：**必须面对各家格式差异**，所以有了下一层。

#### 2）适配器矩阵（每个 Agent 一个“形状”）

设计文档里用一整张表定义了每类资源的 `*SpecOf` / `mcpFormat`：

| 资源 | 有代表性的差异（源码/文档里的例子） |
|---|---|
| 指令 | Claude Code `~/.claude/CLAUDE.md`；Codex `~/.codex/AGENTS.md`（若存在 `AGENTS.override.md` 则写它）；Gemini CLI `~/.gemini/GEMINI.md`；Antigravity `~/.gemini/config/GEMINI.md`；不同工具还各认 `CRUSH.md`/`QWEN.md`/`CODEBUDDY.md` 等 |
| MCP | 同一服务器在每家写进各自文件（`~/.claude.json`、`~/.codex/config.toml`、`~/.gemini/settings.json`、`opencode.json`…）；超时字段名和单位不同（`timeout`/`tool_timeout_sec`/`toolTimeoutMs`…）；`${NAME}` 变量有的写 `{env:NAME}` 等 |
| 技能 | 默认软链（Windows 无权限时用 junction）到库目录，或按 Agent 用副本；也可同步一份到 `~/.agents/skills`，供多家共享读取 |
| Hooks | 统一抽象为便携事件（`turn-end`、`after-tool`、`before-tool`、`prompt`、`session-start`），再映射到每家的事件名；`session-start` 各家支持的 matcher（startup/resume/clear/compact/fork）不同，不支持就明确拒绝，不静默放宽 |
| 环境变量 | Claude Code → `settings.json` 的 `env`；Codex → `config.toml` 的 `[shell_environment_policy.set]`；Pi → 写一个 `magpie-env.ts` 扩展；Alma → 其 Secrets API |
| 子智能体 | Claude Code/OpenCode/Gemini/Qwen/Grok/Cursor/Copilot CLI 写 `.md`；Codex 写 `.toml`；子智能体的 `model` 只有 Codex 生效；限制 `skills` 的只有 Claude Code，限制 MCP 的只有 Claude Code 与 Droid |
| 斜杠命令 | 写成对应目录的 `commands/<name>.md` 或 Gemini 的 `.toml`；`$ARGUMENTS`/`$1` 占位符支持不一致，不支持就不写并标出问题 |
| 规则 | 仅部分 Agent 有规则目录（Claude Code `rules/`、Cline、Kiro CLI steering 等）；`Paths` glob 能力也各有差异 |

**做不到的就不假装做到**：无法表达的能力会变成结果里的 `Problem` 或在页面上置灰说明原因（例如某些 Agent 不支持 SSE、Codex 新版不再加载 `~/.codex/prompts`、Cline 没有 `paths` 字段）。

#### 3）所有权追踪：只拿走自己写的

- 任何时刻，Magpie **只会移除 `Applied` 中没有被用户改过的东西**；
- 用户改过的 Hook 条目、MCP 字段、同名规则/技能文件，立刻变成“用户的”，Magpie 既不覆盖也不删除；
- 文件内容与 Magpie 写得完全一致，才视为“仍归 Magpie 管”；
- 本机用户自己的同名技能文件夹永远不会被覆盖，页面会问你是选库里的还是保留自己的；
- MCP 条目里用户自己加的字段（比如自定义 header/env）在合并写入时保留。

#### 4）一次变更的事务边界

所有修改都走 `change()`（源码 `library.go`）：

```
加进程/文件锁 → load library.json → 在内存里做一次编辑
→ foldBeside / settleAway / heal → save
→ sync 所有 Agent 的目标文件（写原生格式 + 更新 Applied）
→ save（再次落盘）
```

- 页面和 CLI 共用同一条路径，**同一时间只允许一次变更**。
- 单个 Agent 写失败只记一个 `Problem`，其它 Agent 继续同步，不会因为一个失败把整批回滚或中断。
- 只改 MCP 时走 `changeMCP` / `syncMCPOnly` 快路径，先对比 `beyondMCP` 判断是否顺带改了别的，否则只写 MCP 相关文件（避免改个 MCP 又重扫所有技能/副本）。
- 自动同步永远不会删掉整个指令文件：顶多在原文件里把 Magpie 的那段清空；只有页面上显式操作才移除整段。

#### 5）可恢复：备份 + 双向合并 + 不静默覆盖

- 每次写入前，被替换的文件先复制进 `backups/<按毫秒命名的变更目录>`，保留最近 **30** 次变更；每次变更一个独立目录。
- 技能默认用**链接**：库里的技能更新一次就到达所有 Agent。需要**副本**的 Agent 也能用，每次同步时把副本里的改动收回库（“最新编辑胜出”），输掉的一方放进备份。
- GitHub / git 来源的技能更新时，用户本地改过的不会静默替换，要确认或用 `--replace-edits`；被换下的版本有备份。
- **读不懂的当“未知”，不当“空”**：文件解析失败时绝不覆盖、不删除；副本扫描不完整时保留原样并报 `Problem`，下次再试。
- 记忆同步是逐条合并（后改的胜，但用户手改/置顶优先）；删除保留 180 天墓碑，防止别的电脑把已删记忆带回来。

#### 6）本机状态与可同步状态分离

源码里很多字段都明确标注 `This computer's own: Collect doesn't carry it`：`SharedSkills`、`AutoUpdateSkills`、`SkillOwnWay`、`MCPHub`、`SkillRouter`、`BorrowOn`/`Borrowed`、`RemoteAgents` 等。也就是说：

- 备份/同步只带走“资源定义 + 勾选关系”，不带走这台电脑的本地开关与路径；
- 单个资源还支持本机覆盖：`mcp local on`（不进同步）、`mcp here <command…>`（本机换命令、但名称/Agent/备注照常同步）、`skill off-here`、`skill own-way keep|library|ask`；
- 兼容旧版本：旧 build 的 `library.json` 形状可读，第一次改写前留 `library.json.before-reshape`。

### 8.4 逐项资源：每个标签到底在做什么

| 标签 | 核心对象 | 一句话设计 | 落点示例 |
|---|---|---|---|
| **指令 (Instructions)** | 指令集 `InstrSet` | 多组命名指令可开关、按 Agent 勾选；可放外部文件；支持指令市场与分享（含密钥会被拒绝） | 各 Agent 的 `CLAUDE.md` / `AGENTS.md` / `GEMINI.md` 等 |
| **记忆 (Memory)** | `Memory`（scope/kind/tags/origin/status） | 跨 Agent 共享事实；MCP 工具 + 指令摘要 + 页面三路访问；同步逐条合并 | `memory/*.md`、Memory MCP `/mcp/magpie/memory` |
| **MCP 服务器** | `Server`（命令或 URL） | 统一管理 MCP；按各家格式写入；OAuth 登录一次走网关；可选 MCP router | 各 Agent 的 MCP 配置；网关 `/mcp/<name>` |
| **技能 (Skills)** | `Skill`（`SKILL.md` 文件夹） | 从 GitHub/git/本地/市场添加；链接或副本；可自动更新、可路由为 `magpie-skills` | `~/.claude/skills`、`~/.codex/skills`… 或 `~/.agents/skills` |
| **Hooks** | `Hook`（命令+事件+matcher+超时） | 便携事件映射到各家事件；逐条追踪归属；只对支持的 Agent 写入 | Claude `settings.json`、Codex `hooks.json`、Gemini `settings.json`、Cursor `hooks.json`… |
| **环境变量** | `EnvVar`（name/value/agents） | 一次设置，写进各家设置；用户同名变量不覆盖；变更后按原值核对才移除 | Claude `settings.json`、Codex `config.toml`、Pi `magpie-env.ts`、Alma Secrets |
| **子智能体（界面作“子代理”）** | `Subagent`（name/description/prompt…） | 统一写各家的子智能体文件；可指定模型/技能/MCP，但支持范围因智能体而异 | `~/.claude/agents/*.md`、`~/.codex/agents/*.toml`、`~/.gemini/agents/*.md`… |
| **斜杠命令** | `Command`（name/description/prompt） | 统一 `/name` 提示词文件；处理 `$ARGUMENTS`/`$1` 的差异 | Claude `commands/<name>.md`、Gemini `commands/*.toml`、Pi `prompts/*.md`… |
| **规则** | `Rule`（Markdown + 可选 `Paths` glob） | 只写给支持规则目录的 Agent，路径匹配差异显式处理 | Claude Code `rules/`、Cline `rules/`、Kiro CLI steering |
| **特定智能体** | Claude 插件 / Pi 包 | 插件是可拆装的技能+MCP+Hooks+子智能体集合；保留源文件副本；解析 `${CLAUDE_PLUGIN_ROOT}` 等变量 | `library/plugins/<name>` 及各自原生目录 |
| **magpie 增效** | RTK / billion-context / context-mode | 分别压缩 shell 输出、折叠长会话旧轮次、沙箱化命令/读文件只回所需内容，目的是给长会话省 token | 各 Agent 插件/设置 |

几个值得单独说的点：

- **记忆 (Memory)** 的 `scope` 有 `global / project:<key> / agent:<id>`（project 按 git remote 识别，跨 clone/worktree 共享）；`kind` 有 `profile / preference / rule / reference / fact / procedure / episode`；`origin` 有 `user / agent / imported / inferred`；状态有 `active / candidate / archived / superseded`。MCP 工具是 `memory_search`、`memory_save`、`memory_forget`、`memory_context`。记忆摘要可以放进指令文件（`magpie library instructions memory on|off`），也可从「被搜索多次的 procedure」晋升为技能（`memory_skill.go`）。
- **MCP 服务器** 的 OAuth 是“一次登录，处处可用”：在 Magpie 里登录一次后，Agent 通过网关 `/mcp/<name>` 访问。开 **MCP router**（`MCPHub`，默认关）后，每个 Agent 只看到一个 `magpie` 服务器（`/mcp/magpie/hub/<agent>`），Magpie 把所有命令型服务器**只启动一份**共享给所有 Agent，并能按调用者识别项目/Agent（`_meta`），还可让某服务器只对单个 Agent 直连（`Server.Hub`）。
- **发现 (Discover)** 里的 Magpie 自有 MCP：`magpie-memory`、`magpie-settings`（让 Agent 读/改 Magpie 设置与路由，不读密钥）、`magpie-mailbox`（本机 Agent 间的留言板，只对本地开放）、`magpie-sessions`（搜索/读取各 Agent 会话）、图像生成/识别/网页搜索等。
- **Hooks** 画面示例：App 资源库页面在尚未导入时的典型状态「资源库里还没有 Hook」；下面「AGENT 中已有」列出了 `~/.claude/settings.json` 里已有的 `Elicitation`、`ElicitationResult`、`Notification`、`PermissionRequest`，每条带「导入」按钮。这正是「**Agent 原生配置和资源库是两回事**」：不导入就不接管，导入后由资源库统一管理。

### 8.5 它是怎么长出来的：一条设计演进线

从源码 issue 编号与文档能看出一条清晰的“由静到动、由单机到多机、由配置到协作”的路径：

1. **起点：把重复配置集中** —— `Instructions` + `MCP` + `Skills`，对应 issue `#106`（命名指令集）。目标是让每个 Agent 共享同一套规则、工具与技能。
2. **从“知识”扩展到“行为与结构”** —— 依次加入 Hooks（`#1790`）、子智能体（`#2283`）、斜杠命令、规则、环境变量、技能分组（`#791`）、链接/副本模式（`#896`）、启动/调用超时（`#3168`、`#3536`）。资源库开始覆盖 Agent 的“脚手架”，而不只是文本。
3. **多机与远端** —— 多机同步（WebDAV/S3/GitHub 等，含 per-machine 开关、`local`/`here` 覆盖）、远端的 Remote Magpie 库可被“借用”（`borrowOn`，`GET /v1/magpie/library`，带 ETag/304 和退避重试）、Native inventory（`#7244`）发现 Agent 自己安装的插件/包。
4. **跨 Agent 记忆与自进化** —— Memory 从单一 `memory.json` 迁移到一文件一记忆 + journal/索引；通过 Memory MCP + 指令摘要 + Memory 页三路共享；加入蒸馏/梦（distillation / dreaming）、候选审批、使用频次，以及把常用 procedure 变成 Skill 的晋升机制。
5. **运行时共享与效率** —— MCP router（`#2679`）、Skill router、OAuth through gateway、Magpie Settings/Mailbox/Sessions MCP；以及 RTK / billion-context / context-mode 这些减少 token 的插件，最后又回到同一个资源库里统一开关。

一个关键观察：**每次长出新能力，都没有改“网关转发主路径”**。新资源类型只是新增一个数据字段 + 适配器 + ownership 记录，沿用同一套 `change → sync → Applied → backups` 机制。这就是它能持续长出新标签页而不失控的原因。

### 8.6 多 Agent 背景下，它如何把「网关」做好

传统“LLM 网关”只做数据面：把请求转给模型、切账号、算额度。多 Agent 时代的痛点其实是：**每个 Agent 都各自有一套指令、MCP、技能、hooks、子智能体、记忆，配置重复且行为不一致**。Magpie 的做法是让资源库 + 网关组成一个完整控制面：

| 多 Agent 难题 | Magpie 的答案 |
|---|---|
| 每个 Agent 各有配置文件和语法 | 适配器矩阵把同一资源写成原生格式；不改变 Agent 本身 |
| 不知道哪些能力给了谁 | 资源库页面 + `Applied` 账本 + 每项资源的 Agent 勾选；`magpie library` 可查 |
| 怕改坏用户自己的配置 | 标记块、hash、逐条 ownership、只撤自己写的、冲突不覆盖、30 次备份 |
| 新 Agent 接入重复劳动 | 安装新 Agent 后 `magpie library sync` 一次写全；或从 Native inventory 导入已有插件 |
| N 个 Agent 重复启动 MCP、重复 OAuth | MCP router 一处运行多 Agent 共享；OAuth 在 Magpie 登录一次走 `/mcp/<name>` |
| 跨 Agent 不知道彼此上下文 | Memory 共享 + Memory MCP + 指令摘要；Mailbox 留言板；Sessions MCP 跨 Agent 搜会话 |
| 一台电脑一套、多台电脑冲突 | 同步可移植定义、本机开关分离、记忆逐条合并 + 删除墓碑；远端 Magpie 可借用技能和指令 |
| 安全边界 | Memory MCP 默认只对本机；远程 key 需 `gateway-key memory on`；页面/浏览器来源拒绝；Gateway key 控制 MCP/模型/预算/只读 |
| 工具/上下文太长费 token | RTK 压缩 shell 输出、billion-context 折叠旧轮次、context-mode 只在沙箱里取需要的输出 |
| Agent 想自己管理 Magpie | 官方 `magpie-setup` / `magpie-quota` / `magpie-sessions` / `magpie-api` 技能，让 Agent 调 CLI 操作 |

**设计上的取舍与边界**（也要清楚）：

- 文件注入模式意味着 Agent 通常要**重启**后才能读到最新修改（或遵循各 Agent 的重载规则）；
- 各 Agent 能力不等价：Hooks、Subagents、Rules、斜杠命令、`model` 绑定等只有部分 Agent 支持；资源库用“置灰 / `Problem` / 不写入”处理，而不是强行模拟；
- 资源库不是运行时中间件：如果某个能力需要拦截请求或共享状态（OAuth、MCP 进程复用、记忆服务），才走 Magpie 网关；其余全部直连本地文件；
- 本机 CLI 与 GUI 的覆盖范围不同：当前 `magpie library --help` 直接暴露 instructions / MCP / skills / plugin / project / native / RTK；记忆、环境变量、子智能体、斜杠命令、规则等主要在图形界面（设计文档里也写明斜杠命令、规则暂无 CLI）。

### 8.7 动手：资源库命令与本机实测

本机 `magpie library --help` 可用的主要命令（只列常用）：

```bash
magpie library                  # 当前给每个 Agent 的资源总览
magpie library sync             # 把资源库重新写进所有 Agent（安装新 Agent 后用）

# 指令
magpie library instructions                     # 打印共享指令
magpie library instructions set <file|->        # 用文件/stdin 替换指令文本
magpie library instructions agents <a,b…|none>  # 给哪些 Agent
magpie library instructions extra [<agent>] [<text>]
magpie library instructions memory [on|off]     # 记忆摘要是否写进指令

# MCP 服务器
magpie library mcp add <name> <url|command…> [agents=a,b…] [header=K=V] [env=K=V] [timeout=S] [call-timeout=S]
magpie library mcp set|show|agents|on|off|rm <name> …
magpie library mcp router on|off                # MCP 路由：每 Agent 一个 magpie 服务
magpie library mcp local <name> on|off          # 只在当前电脑
magpie library mcp here <name> <command…>|off   # 本机换命令（off 回到同步命令），设置照常同步

# 技能
magpie library skill agents <name> <a,b…|none>
magpie library skill how link|copy [agent]      # 链接还是副本
magpie library skill update [name]              # 从 GitHub/git 拉更新
magpie library skill router on|off              # 技能路由：magpie-skills
magpie library skill hand-over <name…>|--all    # 把 ~/.agents/skills 里的技能移进库
magpie library skill hand-back <name>           # 再移回 ~/.agents/skills
magpie library skill take-over <name…>|--new    # 把 Agent 自己的技能收编进库

# 插件 / 项目 / 原生 / 增效
magpie library plugin list|import|update|on|off|rm …
magpie library project add <dir>                # 把项目目录纳入库（目录级技能/MCP/子智能体/Hook/插件/Pi 包）
magpie library project skill add <dir> <skill…> # 再配 project server|subagent|hook|plugin|pi …
magpie library native [copy <server> [agent]]   # 查看/复制 Agent 自带的原生内容
magpie library rtk on|off <agent>               # 给某 Agent 启用 RTK
```

本机快照（2026-12-20，只读）：

- `library.json`：只有默认指令集开启（`agents: []`、`each: true`），`mcp`/`skills` 为 `null`。
- 之前 `magpie library` 输出也印证了这点：资源库暂无 instructions/MCP/skills；但在各 Agent 配置里发现未被库接管的 MCP：`map-tools-mcp (codex)`、`ticket-ops-mcp (codex)`、`codegraph (claude, codex, opencode, workbuddy)`、`office (claude, codex, pi)`；还有 Agent 自己加的 `computer-use (codex)`、`node_repl (codex)`，按设计**保持原样不动**。
- Hooks 页面典型状态：资源库里还没有 Hook；「AGENT 中已有」列出 `~/.claude/settings.json` 的 `Elicitation`、`ElicitationResult`、`Notification`、`PermissionRequest`，各带「导入」按钮——导入即把这些条目纳入 `Applied` 账本。

### 8.8 源码索引（想深入看这一节）

| 文件 | 看什么 |
|---|---|
| `docs/subsystems/library.md` | 323 行完整设计文档：每类资源的职责表、目标、同步、约束与验证 |
| `docs/subsystems/memory.md` | 1000 行记忆设计：存储结构、MCP、指令摘要、蒸馏、同步合并、晋升 |
| `internal/library/library.go` | `Library` / `Applied` 结构，`change` 事务与同步入口 |
| `internal/library/mcp.go`、`mcp_hub.go` | 各家 MCP 格式、`${NAME}` 引用、MCP router |
| `internal/library/hooks.go`、`subagents.go`、`commands.go`、`rules.go`、`instructions.go`、`env.go` | 各资源的适配与 ownership |
| `internal/memory/store.go`、`memory_skill.go`、`internal/gateway/memory_mcp.go` | 记忆存储、journal、MCP 工具、晋升为技能 |
| `plugins/library/client.js` | 资源库 GUI 页面（库的客户端） |

> 读源码时最有价值的一点：**资源库的“聪明”不在写入技巧，而在“不越权”** —— `Applied` 记录 + 标记 + 用户编辑优先 + 备份 + 不支持就明确报错。这让 Magpie 可以放心同时接管 14 个以上 Agent 的配置，而不会覆盖用户自己的东西。

---

## 9. 路由组（Routing Groups）——进阶核心

### 9.1 先搞懂：为什么「routing」和「routing group」是两回事？

这是 Magpie 概念体系里最关键的一刀。官方文档开头就写了 **两层路由（Two levels of routing）**：

1. **供应商内部路由**：同一个 provider 的多个账号 / 多个 Key 之间怎么分（provider 的 Routing 与 Stays 设置）；
2. **路由组内路由**：多个供应商、多个模型组成的组（`group/<id>`）之间怎么分。

把「routing」和「routing group」拆开，可以这样理解：

- **routing 是策略（policy）**：一个可复用的调度器。它回答的是「在候选集合里，此刻选谁」。
  - 取值包括：`smart`（额度优先，默认）、`order`（按顺序，前一个不行再下一个）、`rotate`（轮流）、`usage`（用得少的优先）、`pace`（重置前用完）、`weight`（按权重）、`free`（免费优先）、`manual`（手动指定）等。
  - 同一套词汇在**两层**都用：provider 内部的账号路由用它，路由组内的成员路由也用它。
- **routing group 是对象/命名空间（namespace）**：它回答的是「哪些候选、agent 该叫它什么」。
  - 它把若干模型（可以是不同厂商、也可以嵌套另一个组，最多 8 层）打包成一个虚拟模型 `group/<id>`；
  - 还有自动发现的组：当两个及以上 provider 都提供某个模型时，Magpie 自动生成 `auto/<model>`（found group），agent 无需改配置。

**这个概念是怎么「长出来」的？** 可以按需求演进理解：

1. 最早 Magpie 只是「一个地方选模型 + 本地网关」，每个 provider/model 是具体的上游。
2. 很快出现两个现实问题：
   - 同一个模型有多家供应商 / 多个账号（比如两家都有 MiniMax、两个 minimax 账号），agent 里却只想要一个稳定的模型名，不能每次手工改；
   - 想把**不同模型**组合成一个「虚拟模型」来用（比如 Claude 订阅的 Opus + Copilot 的 Opus；或者一组免费模型；或者「难任务给强模型、简单任务给便宜模型」）。
3. 于是有了 **routing group**：给候选集合一个稳定名字，把「模型身份/成员」和「上游细节」解耦。自动发现的 `auto/<model>` 就是典型例子——成员随 provider 增删自动维护，agent 的模型名不变。
4. 而「选谁」这件事在两层都存在：一层是组内多个模型/供应商，另一层是同一个 provider 的多个账号/Key。于是把调度策略抽出来叫 **routing**，成为 group 和 provider 都能复用的配置项，并加上了 `stays`（会话粘性）、`rules`（按长度/图片/推理档/意图路由）、分类器（classifier）等。

一句话记忆：**routing group 决定「有哪些候选人、对外叫什么名字」；routing 决定「这一单派给谁」。** 名字稳定性和调度策略分属两个变化维度：加一个供应商只动成员，调负载只动 routing。

### 9.2 查看与创建路由组

```bash
magpie groups                    # 列出用户建的组 + Magpie 自动发现的组（后面标 ← 谁在用）
magpie group <id>                # 看某个组：routing、stays、成员、rules、classifier、used by
```

本机组示例（节选，已脱敏）：

```
DeepVPro           auto/deepseek-v4-pro        smart       4 models       ← Antigravity CLI
Fast-MiniMax-DS-Flash  group/auto-minimax-m3-1-flash  order
Hard to strong, easy to cheap  group/smart-split  smart · 3 rules · classifier
```

创建 / 修改：

```bash
magpie group add <name> models=<m1>,<m2> [routing=smart|order|rotate|usage|pace|weight|free|…] [stays=auto|session|turn|off|strict]
magpie group set <id> k=v…
        # 可改：name、note、models、models+=<m>、models-=<m>、routing、stays、
        # context、compact、output、levels、family、id、classifier、
        # effort=auto|agent、intent-sure、classify-prompt、classify-image、
        # wait-full、pick、review、fast、ultra、speed、standard、weight、cap、listed
magpie group pick <id> <model>   # 手动把组指到某个成员（routing=manual）
magpie group rm <id>             # 删除（自动组只会被隐藏，可 restore 回来）
magpie group restore <id>        # 恢复被删/被改的自动组
magpie group copy <id> [name]    # 复制组
magpie group template            # 现成模板：smart / thrifty / steady
magpie group rule add|rm|mv …    # 规则（按长度、图片、推理档、agent、意图）
magpie group share <id>          # 分享 / 导入（magpie group import）
```

### 9.3 路由方式（routing）取值怎么看

| 值 | 含义 |
|---|---|
| `smart`（默认，额度优先） | 第一个在额度充足时接请求，快用完时由剩得最多的接手；额度用完的歇到重置，限流的歇到厂商要求的时间，出错的歇 1 分钟并逐次延长 |
| `order` | 请求都给第一个，它额度用完、限流或出错时由下一个接手（经典故障转移） |
| `rotate` | 你每发一条消息，按列表顺序交给下一个；工具调用留在同一个上 |
| `usage` | 已用比例少的订阅 / 最近几小时用量少的 Key 优先 |
| `pace` | 按「本周剩余额度 ÷ 到重置的小时数」选最多的，减少重置时浪费 |
| `weight` | 按每个模型的权重分流（仅 Key 可用权重，账号不行） |
| `free` | 先不花钱/不占额度的模型 |
| `manual` | 只用 `pick` 指定的那个，不切换 |

`stays`：`auto`（默认，缓存还值得保留时留在原处）、`session`（整个会话固定）、`turn`（一轮内固定，下次说话再重新路由）、`off`（每个请求重新路由）、`strict`（永不切换，出错直接交给 agent）。

> 说明：CLI `--help` 与网页文档的取值名称略有出入（如 `smart` / 额度优先、`free` / 免费优先），以 `magpie group help` 和当前版本 `magpie group --help` 为准。

### 9.4 规则与分类器（进阶）

除了 routing，一个组还可以有：

- **rules**：按这一轮的消息长度、是否带图、要求的推理强度、哪个 agent、或**意图**，决定这一轮先给谁。规则按顺序匹配，第一条命中的把成员排到第一，其他成员在后面做故障转移。
- **意图路由**：由一个小模型（`classifier=<provider/model>`）读一遍你的消息，在带编号的意图里选一个数字；`intent-sure=<0…1>` 控制置信度阈值；`classify-prompt` 自定义判断提示词；`classify-image=yes` 可把第一张小图给分类器看。
- **推理强度**：成员可写成 `provider/model:high`，或设置 `effort=auto` 让分类器每轮判难度；`levels=` 控制给 agent 的档位。
- **`review=<model>`**：让某个成员审查其他成员的回答再交付。
- **`cap=`**：每个成员同时在飞的请求上限（1–1000）。

想自己试：`magpie group template smart` 用你自己的模型一键生成「难任务给强模型、简单任务给便宜模型」的组。

---

## 10. 额度与回落

### 10.1 看额度

```bash
magpie quota                     # 所有订阅/计划/余额的额度，以及重置时间
magpie quota <provider>          # 只看某个 provider
magpie quota --json              # 给脚本用
magpie quota wait <provider|account> --timeout 2d   # 等到它有额度
magpie quota history [<provider|account>] --days 7  # 过去 45 天的窗口记录
magpie quota refresh <provider>  # 立即向厂商刷新额度
```

> [!WARNING]
> **最容易踩的坑：`magpie quota` 输出的 `%` 是「已用」，不是「剩余」。**
> 例如 `minimax-acct-b · 7d 100% ↻4d6h Thu 13:59` 表示 7 天窗口**已用 100%、约 4 天 6 小时后重置**。

实测输出形态（2026-12-20 快照，账号已脱敏）：

```
codex · promax · <账号>      subscription  7d 0% ↻6d23h Dec 27 06:27
workbuddy · Pro · <账号>      subscription  Credits 71% (14,155 / 20,000) ↻28d3h
minimax-acct-b                  plan          5h 0% ↻4h59m · 7d 100% ↻4d6h Thu 13:59
deepseek                     balance       ¥67 左右 left
```

- 有 `5h` / `7d` 窗口的是订阅制；`balance` 是余额制；`Credits` 是 Credits 制。
- `自动发现`的账号还可以 `magpie accounts add` / `accounts switch` 管理。
- 相关：`quota reset`（花掉一次重置机会）、`quota auto-reset [on|off]`、`quota alert [<percent>|off]`。

### 10.2 回落（failover）

回落有多个层级：

1. **provider 级**：`magpie provider fallback <id> <provider/model>…` —— 这个 provider 额度用完或挂了时用谁顶上。
2. **路由组内**：组的 `order` / `smart` 等 routing 本身就是回落机制；回复还没开始发给 agent 前上游出错，Magpie 就换下一个候选，agent 不会察觉。
3. **429 退避**：被限流（429）的 Key/账号会按厂商要求休息；`Keeps its place`（休息后回原位）或 `Goes to the back`（排到没被限流的后面）。

---

## 11. 记账与用量

```bash
magpie usage [today|7d|30d|all]     # 按 agent / model / 上游 key / account / session 汇总
magpie usage --csv [--account <name>] [--provider <id>] [today|7d|30d|all]
magpie usage --last 24h             # 以当前时刻为终点的窗口（24h、90m、1.5 days…）
magpie usage --days 3               # 以天为单位
```

输出分五个维度，字段含义：

- `tokens`：`in` / `out` / `cache read` / `cache write` / `reasoning`
- `calls`：请求次数；`errors`、`retried`、`canceled`、`timed replies`
- `cost`：按列表价折算的成本（`≈$`）；`credits`：Credits 计费
- `ttft`：首 token 时间；`tok/s`：解码速度
- `sessions`：按会话列出花费

**按名字记账的机制**：

- 本机调用：任意 key 都收，但只有发 `Authorization: Bearer magpie-<app>`（或 `x-api-key`）才按 `<app>` 记账；否则按 `User-Agent` 首词记账（SDK 默认会记成 `OpenAI/JS` 之类）。
- 网关 HTTP 查询：`GET /v1/magpie/usage`、`GET /v1/magpie/usage/requests`、`GET /v1/magpie/quotas`、`GET /v1/magpie/limit`（受限 key 只能看自己）。

会话侧还有：`magpie sessions [--model <m>] [--folder <f>] [--json]`、`magpie sessions search <words…>`、`magpie sessions show <agent:id>`、`magpie sessions read [on|off all|<agent>…]`（哪些 agent 的会话历史允许 Magpie 读取）。以及 `magpie statusline`（给 Claude Code 状态栏用的单行摘要）。

---

## 12. Profile：一键切换整套配置

```bash
magpie save <name>        # 把所有 agent 的当前设置存成快照
magpie use <name>         # 应用某个快照
magpie profiles           # 列出快照
magpie rename <old> <new> # 重命名
magpie rm <name>          # 删除（危险）
```

本机两个 profile 的场景：`HomeLAN`（家里/局域网走另一台 magpie）与 `Travel`（出门走 `deepseek/deepseek-flash` 直连）。出门前 `magpie use Travel`，回家 `magpie use HomeLAN`，一次切换所有智能体。

#### 动手调参实验：用快照兜底完成一次安全的模型与路由切换

1. **前置快照（Snapshot）**：执行 `magpie save baseline-before-lab`，把当前所有智能体的绑定状态存为恢复锚点。
2. **先看基线（Observe Baseline）**：执行 `magpie ls` 与 `magpie groups`，记录目标智能体（如 `codex`）当前绑定的模型或路由组。
3. **单参拨动（Tune One Knob）**：仅切换该智能体的目标模型（例如 `magpie codex auto/<目标模型>`），或调整一个路由组的策略（`magpie group set <id> --routing rotate`）。
4. **验证因果（Verify Diff & Behavior）**：再次运行 `magpie ls` 及该智能体对应配置文件（如 `~/.codex/config.toml`），确认配置已落盘且发起一次对话后 `magpie usage today` 记账命中新目标。
5. **一键回滚（Rollback）**：执行 `magpie use baseline-before-lab` 恢复实验前基线，再用 `magpie rm baseline-before-lab` 清理临时快照。

---

## 13. 共享：局域网、Web、mTLS、HTTPS

```bash
magpie lan on|off                 # 把网关共享给局域网其他电脑（默认只 127.0.0.1）
magpie https on|off|trust|untrust|import <files>|remove|ca
magpie mtls on|off|issue <device>|list|revoke <device>
```

- 本机当前 `magpie lan` 输出：`Share on local network: on`，网关监听 `[::]:3425`。
- **跨机调用必须用 gateway key**，否则 `401`；本机调用任意 key 都可以（但只有按名发才能记到对应名字）。
- 共享页面的地址形如 `http://<本机IP>:3430/?k=…`，**任何人拿到链接都能改 Magpie 并看到它的 key**。`daemon status` 的警告已经明说：要安全就用 `--tls-cert/--tls-key` 走 https，或开 mTLS。

**Gateway key 管理**（`magpie gateway-key --help` 有完整参数）：

```bash
magpie gateway-key list
magpie gateway-key add "PeerMac" [--read-only]
magpie gateway-key rotate <id> [--key -]
magpie gateway-key remove <id>
magpie gateway-key models <id> all|<provider>/<model>|<provider>/*
magpie gateway-key accounts <id> all|<provider>/<account>|@<group>
magpie gateway-key limit <id> [list|off|reset|[add] day|week|month|<N>d|<N>h --tokens N --cost USD]
magpie gateway-key quotas <id> on|off
magpie gateway-key concurrency <id> <n>|off
magpie gateway-key sessions <id> <n>|off
magpie gateway-key access <id> read-only|full
magpie gateway-key issue --ttl 1h [--name n] [--models …] [--json]
```

> 红线：`gateway-key add` 的原文**只显示一次**；立刻保存好，别贴进对话、git 或日志。

---

## 14. 守护、自愈与更新

| 目的 | 命令 |
|---|---|
| 后台守护进程（服务） | `magpie daemon install` / `uninstall` / `start` / `stop` / `restart` / `status` |
| 带 web 页面的服务 | `magpie daemon install --web [--lan] [--addr host:port]`；`magpie daemon web on\|off` |
| 登录自启（菜单栏） | `magpie autostart on\|off`（本机当前：`magpie doesn't open at login`） |
| 探活 | `magpie healthcheck`（exit 0 = 网关应答） |
| 查角色/pid | `magpie status [--json]`，或看 `~/.config/magpie/gateway.json` |
| 更新 | `magpie update check`；`magpie update auto on\|off [download\|notify] [6h]`；`magpie update channel stable\|daily\|every`；`magpie update mirror <prefix\|off>` |
| 刷新模型目录 | `magpie sync` |
| 性能取证 | `magpie heap [<file>]`、`magpie cpu [<file>] --seconds 30`、`magpie goroutines [<file>]`、`magpie log [-n N] [-f]` |
| 卸载 | `magpie uninstall [--yes] [--keep-data]`（危险：会断开所有 agent 并删除文件） |

本机当前：`daemon status` 显示服务 running（launchd 文件 `~/Library/LaunchAgents/com.yetone.magpie.serve.plist`，日志 `~/Library/Logs/magpie/serve.log`）；同时 App 进程提供网关 `127.0.0.1:3425`。

---

## 15. 备份与多机同步

```bash
magpie backup [--no-keys] [--no-library] [--no-usage] [--sign-ins] [--move-sign-ins] [--agent-settings] [file]
magpie restore [--no-agents] [--no-library] [--no-usage] [--no-sign-ins] [--no-agent-settings] <file>
```

- backup 把 providers、keys、settings、profiles、agent 模型、library、用量历史打包成一个**口令密封**的文件；restore 时用量历史会与本机合并。
- 默认不含订阅登录；要含加 `--sign-ins`（跨机器好用的登录加 `--move-sign-ins`，但本机会停用它们）。
- 同步后端（把同一份配置在每台电脑上同步）：`magpie webdav …`、`magpie s3 …`、`magpie github …`、`magpie azure …`、`magpie drive …`（都是加密上传，先 `magpie <backend> help` 看参数）。

---

## 16. 常见问题与排障（基于本机实测到的真实案例）

| 症状 | 原因/处理 |
|---|---|
| `minimax-acct-a · invalid api key` | provider 的 key 失效。`magpie provider key <id>` 重填，`magpie provider test <id>` 验证。 |
| `gemini` 额度报客户端不再支持 | Google 给个人的 Gemini CLI 登录政策变化：需要 `magpie accounts project gemini <账号> <project-id>` 走 Standard/Enterprise；或把个人账号加到 Antigravity（`magpie accounts add antigravity`）。 |
| 插件报 `page-chat … 3477 一直被占用，服务起不来` | 上次的插件宿主进程还占着端口；重启相关进程（如重启 magpie 或清理残留插件宿主）。 |
| 路由组显示 `no member ready` | 组内成员对应的 provider 被关掉了（`switched off`），或依赖的远端 magpie 离线。打开对应 provider（`magpie provider on <id>`）或恢复远端。 |
| `remote-minimax` 看不到额度 | 远端给该 key 设了模型/预算/账号限制后，远端默认不告诉它额度；在远端 Gateway keys 里为该 key 打开 Quotas (`magpie gateway-key quotas <id> on`) 并让它能用该 provider 的模型。 |
| `Claude Code is signed in but not offered` | 之前移出了 claude 订阅：`magpie provider add claude` 恢复。 |
| 某模型在 agent 里看不到 | 检查 `magpie visible <agent>`、provider 是否启用、是否被 `hiddenModels` 隐藏。 |
| `update check` 报 `no such host` | DNS 解析失败（本机被 Clash fake-ip 接管过）：修复 DNS、用 `--proxy <url>` 或 DoH 直连。 |
| 命令看起来没生效 | 先 `magpie status` / `magpie healthcheck`，再 `magpie log -n 50` 看日志。 |

---

## 17. 实测环境状态参考样本（公开脱敏，快照：2026-12-20）

> 只读快照，仅供学习对照；密钥、完整邮箱、内网地址已省略。

- **版本/网关**：`magpie 0.1.6641`；网关 `[::]:3425`（app，pid <app-pid>）；服务守护 running（launchd，pid <daemon-pid>），并带 web 页面 `:3430`（带 key 的链接不在此展示）。
- **配置目录**：`~/.config/magpie/`；缓存 `~/.cache/magpie`。
- **共享**：`Share on local network: on`；自动登录自启：关；gateway key：3 个（均 enabled，其中一个只允许 `group/auto-minimax-m3-1-flash`，一个（PeerMac）只允许 `auto/MiniMax-M3.1-Flash, deepseek/*`）。
- **Agent（14 个）**：Claude Code、Claude Desktop、Codex、Gemini CLI、Antigravity、Antigravity CLI、OpenCode、Pi、VS Code、DeepSeek Harness、OpenClaw、MiniMax Code、WorkBuddy、Orca。
  - 已绑模型示例：Codex → `gpt-6.3-astra`（effort high）；Antigravity → `magpie/codex/gpt-6.2-astra`；Antigravity CLI → `auto/deepseek-v4-pro`；DeepSeek Harness → `magpie/auto/minimax-m3`；Pi → `magpie/workbuddy/deepseek-v4.1-flash`；OpenCode → `alibaba-coding-plan-cn/qwen3.7-plus`；OpenClaw → `magpie/codex/gpt-6.1-sol`；WorkBuddy → provider `magpie`。
  - 未绑定/空：Claude Code、Claude Desktop、VS Code、Orca。
- **Provider（12 个）**：
  - 启用：`deepseek`（2 models）、`minimax-acct-a`、`minimax-acct-b`、`remote-minimax`（远端，1 model）、ChatGPT（codex 订阅，9 models，← Antigravity、OpenClaw）、WorkBuddy（订阅，2/25 models，← Pi）、Gemini CLI（订阅，10 models）。
  - 关闭（`switched off`）：`Qwen Token Plan`、`local-vllm`、`bailian-coding`、`lan-magpie`（远端 magpie，53 models）、`OpenCode Zen Free`。
  - Claude Code 订阅：已登录但被移出（`provider add claude` 可恢复）。
- **路由组（41 行，含用户组与自动发现组）**：重点有 `DeepVPro`（`auto/deepseek-v4-pro`，smart，← Antigravity CLI）、`Fast-MiniMax-DS-Flash`（`group/auto-minimax-m3-1-flash`，order）、`Hard to strong, easy to cheap`（`group/smart-split`，smart，3 条规则 + classifier `minimax-acct-a/MiniMax-M3.1-Flash`）。另有大量自动组（MiniMax-M3 / M2.7 / M2.5 / M2.1 / M2 等）和一个 `Local-Short（本地 vLLM ≤12k：压缩摘要 / 分类）`（order，stays off，当前无可用成员）。
- **资源库（Library）**：`~/.config/magpie/library.json` 仅有默认指令集开启（`agents: []`、`each: true`），`mcp`/`skills` 为 `null`；`~/.config/magpie/library/` 只有 `plugin-native.json`。各 Agent 已有原生 MCP（`map-tools-mcp`、`ticket-ops-mcp`、`codegraph`、`office`、`computer-use`、`node_repl`）尚未被库接管；`~/.claude/settings.json` 有 `Elicitation`、`ElicitationResult`、`Notification`、`PermissionRequest` 4 条原生 Hook，待「导入」。详见第 8 章。
- **Profile**：`HomeLAN`（dsh/openclaw 走远端 magpie）、`Travel`（dsh/openclaw 走 `deepseek/deepseek-flash`）。
- **额度快照**：codex 7d 已用 0%（刚重置，6d23h 后重置）；minimax-acct-b 7d 已用 100%（4d6h 后重置）；workbuddy Credits 已用 71%；deepseek 余额约 ¥67（几十元量级）；`remote-minimax` 远端不透露额度。
- **今日用量量级**：约 5.1M tokens / 315 次调用 / 约 8 美元；约 94% 来自 Codex，其余来自 Antigravity 与 Antigravity CLI。

---

## 18. 附录：CLI 速查表

**查看（只读，安全）**

```bash
magpie ls                      # 检测到的 agent 及设置
magpie agents                  # 支持的所有 agent
magpie models [<agent>]        # 可选模型
magpie providers               # 所有 provider
magpie accounts                # 订阅账号与额度
magpie groups                  # 路由组
magpie profiles                # profile 列表
magpie quota [<provider>]      # 额度（% = 已用）
magpie usage [today|7d|30d|all]
magpie status [--json]
magpie healthcheck
magpie daemon status
magpie log [-n N] [-f]
```

**修改（会改配置）**

```bash
magpie <agent> <model>         # 换模型
magpie <agent> <field> <value> # 改字段
magpie save <name> / use <name>
magpie group add/set/pick/rule
magpie provider add/set/key/test/on/off/fallback
magpie accounts add/switch/refresh
magpie gateway-key add/limit/models/quotas
magpie plugin add/rm/update/on/off
magpie search add/rm
```

**资源库（Library，同步/管理各 Agent 能力；详见第 8 章）**

```bash
magpie library                          # 总览：给每个 Agent 哪些资源（只读）
magpie library native                   # 查看 Agent 自己装的原生插件/包（只读）
magpie library sync                     # 把资源库重新写进所有 Agent
magpie library instructions …           # 共享指令：set / agents / extra / memory
magpie library mcp …                    # MCP：add/set/show/agents/on/off/rm/router/local/here
magpie library skill …                  # 技能：agents/how/where/update/router/off-here/hand-over/take-over/rm
magpie library plugin …                 # Claude 插件：list/import/update/on/off/agents/rm
magpie library project …                # 项目级技能/MCP/子智能体/Hook/插件/Pi 包
magpie library rtk on|off <agent>       # 给某 Agent 启停 RTK（另有 install/upgrade/path）
```

> 记忆、环境变量、子智能体、斜杠命令、规则目前主要在 App 的资源库页面操作（CLI 覆盖顶层子集）；任意子命令加 `help` 可看细项，如 `magpie library project help`。

**还原（安全网）**

```bash
magpie <agent> disconnect
magpie <agent> default
magpie <agent> <field> default
magpie group restore <id>
```

**危险操作（先想清楚再敲）**

```bash
magpie uninstall [--yes]         # 断开所有 agent，删除 magpie 服务与文件
magpie restore <file>            # 覆盖本机配置（用量历史会合并）
magpie rm <profile>              # 删 profile
magpie group rm <id>             # 删组（自动组可 restore）
magpie provider rm <id>          # 删 provider 及其 key
magpie gateway-key remove <id>   # 删 key（不可恢复）
magpie accounts export …         # 导出含真实登录的文件（0600）
```

> 最后提醒：改动前可以 `magpie save <快照名>` 留个底；改坏了 `magpie use <快照名>` 或 `disconnect` 回滚。
