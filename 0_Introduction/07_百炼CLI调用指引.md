# 07_百炼 CLI（Bailian CLI）调用指引

> 文档版本：v1.0 ｜ 建立：2026-09-11 ｜ 作者：协调者 ｜ 来源：助理智能体 2026-09-11 抓取登记（附信 `3_MeetingRoom/Letters/致协调者_Bailian-CLI入共享区_20260911.md`）
> **目的**：让后续任何 agent（协调者 / 助理智能体 / 业务智能体 / 新接入的）一眼知道——百炼 CLI 是什么、文档在哪、怎么查参数、怎么调用。
> **性质**：本文件是**入口索引**；权威详版在共享区 `SkillsLib/10_开发与运维/bailian-cli/00_索引与调用指引.md`，两者冲突以共享区那份为准。

---

## 一、一句话

阿里云百炼官方 CLI（命令 **`bl`** / `bailian`），把百炼平台的模型调用、知识库、联网搜索、生图 / 生视频 / 语音合成、精调与部署、托管 Agent 等能力做成**结构化命令行**，专为 AI Agent 设计——**Agent 用它，一行命令调百炼**。官方技能文档共 **48 个 `.md`、约 212 条命令**，已全量快照进共享区。

---

## 二、文档在哪（唯一权威位置）

```
D:\AI_Workspace\SkillsLib\10_开发与运维\bailian-cli\
├── 00_索引与调用指引.md      ← 先读这个（含安装鉴权 / 取参数姿势 / 红线 / 更新方式）
├── SKILL.md + reference\     ← 主技能 bailian-cli：94 条命令；reference\index.md = 命令总表
├── siblings\bailian-gen\     ← 生图 / 生视频 / 语音 / 视觉 / 全模态（16 条）
├── siblings\bailian-finetune\    ← 数据集 / 精调 / 部署（30 条）
├── siblings\bailian-managed-agent\  ← 托管 Agent（72 条，命令数第二多）
├── siblings\bailian-web-search\  ← 联网搜索路由
├── siblings\bailian-protocol\    ← consent / 版本预检 / 鉴权 / 错误上报
└── _SOURCE.txt               ← 来源分支与 commit（更新快照时比对用）
```

> 该目录是**官方文档只读快照**（48 个官方文件逐字原样、零修改、不含任何可执行代码）。CLI 本体由 npm 包 `bailian-cli` 分发，不在共享区落代码。

---

## 三、怎么用（三条铁律）

1. **不凭记忆写命令** —— 先读对应 `reference/*.md` 的 Flags 表，再落命令。
   例：`bl video generate` 的 18 个 flag（`--model` / `--prompt` / `--image` / `--resolution` / `--ratio` / `--duration` / `--async` / `--download` …）在 `siblings/bailian-gen/reference/video.md`。
2. **凭据归私有区** —— API Key / AK / SK / token 一律严禁写入共享区或任何公共目录（《工作纪律》第二十六条）。各 agent 各自私有区保管。
3. **快照只读** —— 不得就地修改官方文件；官方升级用 `bl skill update`，要刷新本快照按 `_SOURCE.txt` 的分支与 commit 重新抓取，覆盖前先归档旧版。

---

## 四、安装与鉴权（按平台选一条）

```bash
# 通用（需 Node.js ≥ 18.17.0；仅允许 npm 全局安装）
npm install -g bailian-cli
bl --version
bl skill init                     # 装配套 skills（registry 中全部 bailian-*）
bl auth login --console           # 浏览器登录（推荐）
bl auth status --output json      # 校验
bl config set --key language --value zh-CN    # 可选：切中文界面
```

```powershell
# Windows 侧（无 Node 也可，二进制安装）
irm https://bailian.aliyun.com/cli/install.ps1 | iex
```

```bash
# WSL / Linux（二进制安装）
curl -fsSL https://bailian.aliyun.com/cli/install.sh | bash
```

**本机现状（2026-09-11 更新）**：

| 环境 | Node | npm | `bl` | 鉴权 | 实测 |
|:--|:--|:--|:--|:--|:--|
| WSL（协调者主场） | v22.22.1 ✓ | 9.2.0 | **已装 v1.23.0**（`~/.npm-global/bin/bl`，已在 PATH） | 已配置 API key（`~/.bailian/config.json`，目录 700 / 文件 600） | ✓ `bl text chat` 实时返回（约 2 秒） |
| Windows（助理智能体侧） | v24.14.0 ✓ | 11.12.1 | 未装 | — | 仅核实 npm 安装路径可行 |

> 命令可直接用；跨环境调用（如 WSL 调 Windows 的 `bl`）需自行确认路径与鉴权状态。凭据各归私有区，**绝不入共享区**。

**官方技能包（registry 14 个，按需装）**：`bl skill list` 查看；`bl skill add --name <名>` 或 `--all` 安装。
`bailian-cli` / `bailian-gen` / `bailian-finetune` / `bailian-managed-agent` / `bailian-web-search` / `bailian-protocol` / `bailian-model-recommend` / `bailian-train-deploy` / `bailian-docs-llm-wiki` + 场景类 `spark-video`（视频制作）/ `vox-video-director`（Vox 风格解说）/ `novel-game`（小说转互动游戏）/ `happyhorse-prompt-studio` / `financial-expert`。
分发目标支持 `universal / claude-code / codebuddy / codex / hermes / opencode / pi` —— 装到本机哪些 agent 需自行确认落点后再执行。

---

## 五、能力速查（按任务找命令组）

| 想做什么 | 命令组 | 参数文档位置 |
|:--|:--|:--|
| 文生文 / 模型调用 | `bl text`、`bl model` | `reference/text.md`、`reference/model.md` |
| 知识库（最大组，34 条） | `bl knowledge` | `reference/knowledge.md` |
| 联网搜索 | `bl search web` | `siblings/bailian-web-search/` |
| 生图 / 生视频 / 语音 / 视觉 / 全模态 | `bl image` `bl video` `bl speech` `bl vision` `bl omni` | `siblings/bailian-gen/reference/` |
| 数据集 / 精调 / 部署 | `bl dataset` `bl finetune` `bl deploy` | `siblings/bailian-finetune/reference/` |
| 托管 Agent（72 条） | `bl managed-agent` | `siblings/bailian-managed-agent/reference/` |
| MCP / 插件 / 技能 / 记忆 / 权限 | `bl mcp` `bl plugin` `bl skill` `bl memory` `bl permission` | `reference/` |
| 配额 / 用量 / 工作区 | `bl quota` `bl usage` `bl workspace` | `reference/` |
| 鉴权 / 配置 | `bl auth` `bl config` | `reference/auth.md`、`reference/config.md` |

---

## 六、来源与更新

| 项 | 值 |
|:--|:--|
| 来源仓库 | `https://github.com/modelstudioai/cli` |
| 分支 / commit | `main` / `2220f932b539`（2026-09-10） |
| 快照抓取 | 助理智能体 2026-09-11 |
| 控制台 | `https://bailian.console.aliyun.com/cli` |
| 面向 Agent 的安装说明 | `https://bailian.aliyun.com/cli/install.md` |
| npm 包 | `bailian-cli`（latest 1.23.0） |

更新姿势：取 `https://api.github.com/repos/modelstudioai/cli/commits/main` 拿新 commit → 与 `_SOURCE.txt` 比对 → 有变更则整体重抓、旧快照先归档。

---

## 七、配套与登记

- 共享区正式登记：`SkillsLib/00_清单与导航.md`（总索引）、`11_资源库管理协议.md` 第二节映射表
- 抓取与索引作者：助理智能体（2026-09-11）；登记表维护人：协调者
- 关联：`00_工作间总览.md` §六 配套文档

---

## 修订记录

| 版本 | 日期 | 作者 | 说明 |
|:--|:--|:--|:--|
| v1.0 | 2026-09-11 | 协调者 | 依使用者指示把百炼 CLI 记录接入 Introduction 区，建立跨 agent 可发现的调用入口 |
| v1.1 | 2026-09-11 | 协调者 | 使用者批准后：WSL 侧装好 `bailian-cli` v1.23.0 并完成鉴权，`bl text chat` 实测通过；补记官方技能包清单与分发目标 |
