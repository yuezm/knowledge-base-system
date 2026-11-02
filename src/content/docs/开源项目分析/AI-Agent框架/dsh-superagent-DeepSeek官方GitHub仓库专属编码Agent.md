---
title: dsh-superagent — DeepSeek 官方的 GitHub 仓库专属主动式编码 Agent
description: DeepSeek 官方开源的 GitHub 仓库专属主动式编码 Agent，DSH plugin bundle 形态，Source/Trigger/Eval/Mandate/Ticket 六概念授权模型；本机实测在 WSL 部署成功
status: active
tags: [ai-agent, ai-coding, agent-orchestration, github, deepseek, authorization, self-hosted]
related:
  - 开源项目分析/Agent协作工作台/Multica-人机同编的Agent协作工作台
  - 开源项目分析/Agent协作工作台/Agent协作工作台赛道对比
  - 开源项目分析/AI-Agent框架/Pydantic-AI-类型安全的Python-Agent框架
  - 开源项目分析/AI编码工程化/Ralph-Autonomous-AI-Coding-Loop
  - 开源项目分析/AI编码工程化/AI编码质量体系-六层判定结构与落地路径
  - 开源项目分析/阅读/DeepSeek-Super-agent架构-双层事件驱动与存算分离
---

# dsh-superagent — DeepSeek 官方的 GitHub 仓库专属主动式编码 Agent

> 仓库：<https://github.com/deepseek-ai/dsh-superagent-prototype>
> 配套文档：<https://www.deepseek.com/en/harness/>
> 采集时间：2026-11-02（数字均为当日 GitHub API 实抓；部署部分为本机 WSL2 实跑验证）

## 一句话定位

DeepSeek 官方开源的「**一个仓库的专属主动式编码同事**」：监听 GitHub（可选 + 飞书）→ 评估请求是否被授权 → 生成工单 → 在自己的 agent session 和独立目录里干活 → 以 PR / 评论回复原对话。它的独特之处不在「会写代码」，而在**把「谁有资格派活」做成了可执行的授权模型**。

## 项目总览（2026-11-02 实抓）

| 维度       | 数据 / 评价                                                                                    |
| ---------- | --------------------------------------------------------------------------------------------- |
| 项目类型   | DSH (DeepSeek Harness) plugin bundle —— 主动式编码 Agent 系统                                |
| Stars      | **11,268**（创建于 2026-10-31，发布仅 2 天）                                                   |
| Forks      | 1,145                                                                                          |
| 提交历史   | **仅 1 次提交**，无 tag、无 release、issue 全关                                                 |
| 语言 / 规模 | TypeScript，111 个源文件 + 65 个测试文件                                                       |
| License    | MIT                                                                                            |
| 成熟度     | ⚠️ 官方自述「研究原型，非官方产品」「may still contain bugs」「工程实践可能不一致」              |

> ⚠️ 成熟度提醒：仓库创建 2 天、1 次提交、11k star——是**发布热度**而非长期口碑。依赖链全是 `@deepseek-ai/dsh@0.2.1-alpha.2` 系列 alpha 包。

## 它是什么形态（关键认知）

**不是独立 CLI，而是 DSH 的一个 bundle。** 装法：

```bash
npm install -g @deepseek-ai/dsh
git clone https://github.com/deepseek-ai/dsh-superagent-prototype.git
cd dsh-superagent && pnpm install && pnpm build
dsh superagent --from-default-profile web --dump-config > /dev/null
dsh plugin --profile superagent add "link:$PWD"
```

装完后在 DSH Web 面板侧栏出现 **Superagent** 入口，一个独立的 DSH profile（默认 `superagent`）承载它，面板默认端口 `3082`。

官方对「怎么用」的答案只有一句：**让 coding agent 读 SETUP.md 带你装**（每次只问一个问题 → 给推荐答案 → 收齐后一次性给计划 → 确认后执行；密钥绝不进聊天）。

## 核心设计：六概念的授权模型

这是本项目最值得学的地方（docs/001 域模型）：

| 概念       | 含义                                                                     |
| ---------- | ------------------------------------------------------------------------ |
| **Source** | 事件流（GitHub / 飞书）。一个 kind = 一种实现，一个 instance = 一份配置    |
| **Trigger** | 一个不可变事件（幂等单元，重复接收只产生一个工单）                        |
| **Thread** | 按时间排序的触发序列，Eval 在其上串行执行                                 |
| **Eval**   | 两层判断：Gate（谁有资格）→ Assessment（模型研判）                         |
| **Mandate** | 一次 accept 授予的权限：策略版本 + 范围 + 强度（不可变，人停才撤销）      |
| **Ticket** | 一个被授权的工作单元，自己定义状态，不跟随 executor                       |

另两个支撑概念：**Assignment**（工单↔执行器实例绑定）与 **Subscription**（工单↔线程多对多，让后续讨论自动抵达 Agent 而无需再次 @）。

### 授权强度的三档判定

```
explicit  = 白名单本人 + 明确 @ 了 agent        → 任何模式都接单
inferred  = 推断（如白名单外的人跟帖已有工单）   → 取决于 accept mode
not admitted = 其他 bot / 被忽略的信号
```

`accept mode` 三档：`off`（全禁）→ `observe`（**默认**，只记录「would accept」不真接）→ `auto`（真接）。官方建议**先 observe，看清行为再切 auto**。

### 域模型里明确「拒绝」的概念（同等重要）

作者在 docs/001 列了一张「Rejected concepts」表，这是全文最有信息量的部分之一：

- 不把 Principal / Membership 当实体，**不在不同 Source 之间映射身份**（「一个人有多个账号」是 prompt 文本，不是领域概念）
- Eval **不调度延迟触发器**（需要等待的条件应该做成一个 Source）
- Ticket 状态**不跟随 DSH Session**（一个工单可被交接、恢复、多执行器执行）
- 不从报告的自由文本**推断「等待人」**（需要结构化字段）
- Policy 变更**不取消运行中的工单**（半途而废更糟；变更只记录并投递）

## 三个 Source / Channel 实现

| 层     | GitHub                                          | 飞书                          |
| ------ | ----------------------------------------------- | ----------------------------- |
| 接收   | 通知、订阅的 Issue/PR、CI 变化、PR 合并关闭     | 实时事件、历史恢复、话题轮询  |
| 回复   | 评论、review thread 回复                        | 话题回复                      |
| 边界   | 不支持 GitHub Enterprise Server；不能是 GitHub App（要读通知） | `lark-cli` 必须限制为 bot 身份 |

扩展新 Source 的完整配方在 docs/008（含代码骨架、id 稳定性要求、幂等发送、scope/channel/threadContext/policy 各接口）。

## 本机实测：WSL 部署成功（Windows 原生失败）

### 为什么必须用 WSL

官方 `scripts/dsh-superagent` 是 **Python + `fcntl` + `tmux` + `ps`**，全 POSIX 专属。Windows 原生实测失败：

| 失败点                | 根因                                                     |
| --------------------- | -------------------------------------------------------- |
| 官方 start/stop 脚本  | Python 无 `fcntl`；无 `tmux`                             |
| `pnpm check` 37/1197 失败 | 集中在 8 个平台相关测试文件（`stateDir` schema 要求 `/^\//`、PATH 分隔符、`spawn python3 ENOENT`、NTFS 无 mode 0o777 语义） |
| `stateDir` 路径       | Windows 必须写 `/Users/...`（斜杠开头）；写 `C:/...` 被 schema 拒，写 `/C:/...` 被拼成 `C:\C:\...` |

**WSL 环境实测齐备**：tmux 3.6 / Python 3.14.4 / gh 2.96.0 / git 2.53 / Node 22.22.3（nvm）/ pnpm 11.7 / dsh 0.2.1-rc.3 / lark-cli。

> 坑：WSL 的 nvm 在非交互 shell 不加载 PATH，必须 `source ~/.nvm/nvm.sh && nvm use 22`（已加进 `~/.bashrc`）。

#### 更隐蔽的一层：WSL 里 `node`/`dsh` 有两个来源

从 Windows 侧装过 nvm 的话，WSL 的 PATH 里会同时有：

```
 1: /home/keven/.nvm/versions/node/v22.22.3/bin   ← Linux 的 node/dsh（正确）
30: /mnt/c/nvm4w/nodejs                          ← Windows 的 node/dsh（抢占者）
```

`/mnt/c/nvm4w/nodejs` 排在**第 30 位**。后果分两种，取决于有没有 source nvm：

| 场景                             | `dsh` 解析到                    | 症状                                             |
| -------------------------------- | ------------------------------- | ------------------------------------------------ |
| source 了 nvm                    | `~/.nvm/.../v22.22.3/bin/dsh`   | ✅ 正常（0.2.1-rc.3）                           |
| **没 source（脚本/非交互 shell）** | `/mnt/c/nvm4w/nodejs/dsh`        | ❌ `exec: node: not found`（Windows 的 shim 找不到 WSL 的 node） |

判定命令（两条结果不一致就说明踩到了）：

```bash
command -v dsh && dsh --version
ls ~/.nvm/versions/node/v22.22.3/bin/dsh && ~/.nvm/versions/node/v22.22.3/bin/dsh --version
```

**修法**（已写进部署脚本的环境检查块）：无条件把 nvm 的 node 22 目录**前置**到 PATH，压过 `/mnt/c/nvm4w`：

```bash
export PATH="$HOME/.nvm/versions/node/v22.22.3/bin:$PATH"
export PATH="$HOME/.local/bin:$PATH"
```

实测：裸环境（`env -i`，不继承任何 PATH）下跑修复后的检查块，正确解析到 node v22.22.3 + dsh 0.2.1-rc.3。

### 决定性证据：Windows 的失败纯属平台限制

Windows 上那 37 个失败**全部是平台限制，不是代码缺陷**——在 WSL（Linux）上跑同一份代码：

| 环境 | 测试总数 | 通过 | 失败 | 失败文件 |
| ---- | -------- | ---- | ---- | -------- |
| Windows 原生 | 1197 | 1160 | **37** | 8 个（`commands` / `deployment` / `docs` / `environment` / `runtime` / `service-script` / `sources` / `store`） |
| **WSL (Linux)** | 1197 | 1196~1197 | **0~1** | 最多 1 个 flaky（`sources.spec.ts` 飞书事件消费），**8 个平台相关文件全部通过** |

这条对照说明两件事：① 仓库代码本身质量可靠、测试是真实有效的（不是空壳断言）；② 官方选 POSIX-only 的运维脚本是有依据的，不是偷懒。

> Windows 失败信息的特征也印证了这一点——报错全是 `spawn python3 ENOENT`（无 python3）、`expect('/usr/bin:node_modules/.bin')`（PATH 分隔符是 `:`）、`stateDir` 正则不匹配 `C:\...`、`mode & 0o777` 在 NTFS 上无意义——**没有一条是逻辑错误**。这些文件在 Linux 上 100% 通过。

#### ⚠️ 但 Linux 上也有一个真实的 flaky test（别被单次全绿骗了）

`sources.spec.ts` 里「feishu event consumer … reports a malformed line without stopping」这条**存在测试内竞态**，实测 3 次全量跑 = **2 次失败 + 1 次通过**：

```
run #1: Test Files 1 failed | 58 passed   Tests 1 failed | 1196 passed
run #2: Test Files 1 failed | 58 passed   Tests 1 failed | 1196 passed
run #3: Test Files 59 passed (59)         Tests 1197 passed
```

**根因**（`src/sources/feishu-loops.ts`）：同一个 health 槽位被两条流竞争，`ctx.report` 是后写覆盖语义——

| 流   | 事件                                | 上报                          |
| ---- | ----------------------------------- | ----------------------------- |
| stderr | `[event] ready`                    | `state: 'ready'`（line 83）  |
| stdout | 某行 JSON 解析失败（`'not json'`） | `state: 'error'`（line 96）  |

测试用 `waitFor(om_3 已入库)` 保证 error 已上报，但 `[event] ready` **若在此之后才到达**，就把 error 覆盖回 ready → 断言 `state: 'error'` 失败。单独跑该文件（71/71 通过）时序恰好不同，全量跑时负载高、stderr 晚到 → 失败。

> 这条 flaky 的性质值得记：**不是随机噪声，而是确定性的时序竞争**（3 次跑 2 败 1 过，失败点固定在同一断言）。属于上游仓库的测试缺陷，不影响生产代码逻辑——生产路径上 `ready` 与 `error` 的先后同样是"最后写入者赢"，但真实场景里 ready 先到、后续错误再覆盖，语义正确。

### 部署结果

```
scripts/dsh-superagent start   → 正常返回
scripts/dsh-superagent status  → 退出码 0
runtime: ready | github: ready | setup: null | errors: {}
overview.problems: []
```

配置的四个块（全部通过 `PUT /orchestrator/api/settings/{block}` 写入）：

| 块              | 内容                                                                    |
| --------------- | ----------------------------------------------------------------------- |
| `source:github` | repository=`yuezm/assets`、cli=`~/.local/bin/gh-agent`（独立 GH_CONFIG_DIR） |
| `policy`        | `sources.github.allowed=[{id:"yuezm"}]`（白名单）                        |
| `eval`          | mode=`observe`（默认，只记录不执行）                                     |
| `executor`      | maxWorkers=3、prepare 命令（每工单 git clone/checkout 到 `agent/<name>` 分支） |

面板截图确认六个标签页（概览/来源/触发/评估/执行/设置）正常渲染，「系统问题」清零。

### 一个必须知道的硬约束

**agent 账号自己发的内容永远不构成触发。** 源码 `src/sources/github.ts` 里显式过滤：

```ts
const { login } = ctx.deployment.github
if (sameName(item.user.login, login)) continue   // 丢弃 agent 自己的消息
```

而 GitHub 也不会给同一账号发通知。所以**端到端触发必须有两个 GitHub 身份**：一个当 agent，一个当「提需求的人」。本机只有 `yuezm` 一个账号，因此只验证到「配置全部生效 + Source 正常轮询」，未验证到「工单实际跑起来」。

这正是官方 SETUP.md 把「注册专用 agent 账号」划为 operator step（Agent 不能代劳）的原因。

## 安全边界（务必读）

- worker preset 是 **`danger-full-access`**，以 operator 的 OS 用户身份运行，能读你的家目录
- 账号 wrapper（`gh-agent`）只是「**默认用谁的凭证**」，**不是隔离边界**——worker 仍可用绝对路径执行任意程序
- 想真隔离，得单独开一个只含 agent 凭据的 OS 账号
- `observe` 模式建议作为起点：先看它「本来会做什么」，再放开

## 官方给操作者的三条铁律（docs/000）

1. **Start narrow** —— 白名单从短名单开始，主动工作先只记录
2. **Tune for less noise** —— 噪音大就改短改严 prompt，或暂停；**别加更多消息去解释噪音**
3. **Do not use it to produce volume** —— 批量 PR、广播消息、无效工作对团队是净负
4. **Own what it says** —— agent 以你的名义发言，你对它说的话负责

## 值得学 vs 需要警惕

**✅ 值得学**

- 六概念授权模型（Source/Trigger/Thread/Eval/Mandate/Ticket）+ Rejected concepts 表，是「多 agent 授权边界」的高质量参考答案
- 提示词分层与优先级写得极清楚：**事实（工具与宿主强制）> 内置与生成段 > 规则覆盖 > 团队段 > 外部文本（永远只是数据）**
- 「不阻塞的路由」：主 Session 只做路由，不做技术决策；前台命令 5 秒转后台，长命令不阻塞人的新消息
- 每个 Ticket 一个独立目录 + 独立 session，可并行、可交接

**⚠️ 需要警惕**

- 研究原型：1 次提交、无 release、依赖 alpha 包、官方自述「可能有 bug」
- 平台绑定 POSIX（tmux/fcntl/sh），Windows 必须走 WSL
- 权限模型是「便利优先」：`danger-full-access` + wrapper 非隔离
- 与仓库强绑定：只服务**一个** GitHub 仓库；多仓库需自己按 docs/008 扩展 Source

## 选型建议

- 📌 **选它当**：你要给**单个仓库**配一个「能自己接 issue、开 PR、认领活」的常驻 agent；且能接受把它跑在 WSL/Linux 上；且愿意先读 docs/000–005 再动手
- 📌 **选别家当**：需要多仓库 → 扩 Source 成本高；需要 Windows 原生 → 官方脚本跑不起来；需要企业级权限隔离 → 它的模型不提供，得自己套容器/OS 账号；只想「让 agent 帮忙写代码」而非「让 agent 自己接单」→ 直接用 Claude Code / Codex / Hermes 之类更省事
- 📌 **当参考实现读**：只想解决「agent 授权边界怎么建模」→ 直接读 docs/001 与 docs/002，不一定要部署

## 参考

- [[开源项目分析/Agent协作工作台/Multica-人机同编的Agent协作工作台|Multica — 人机同编的 Agent 协作工作台]] — 同为「让编码 agent 自己接 issue」的形态，但 Multica 是收编已有 CLI 的看板层，dsh-superagent 是自带 LLM loop 的授权模型本体层，两者可对照分层
- [[开源项目分析/Agent协作工作台/Agent协作工作台赛道对比|Agent 协作工作台赛道对比]] — 跨层对比总表，dsh-superagent 属本体层
- [[开源项目分析/AI-Agent框架/Pydantic-AI-类型安全的Python-Agent框架|Pydantic AI — 类型安全的 Python Agent 框架]] — 另一条「用类型系统约束 agent 边界」的路线
- [[开源项目分析/AI编码工程化/Ralph-Autonomous-AI-Coding-Loop|Ralph — Autonomous AI Coding Loop]] — 自主循环的另一种形态（无 GitHub 派活入口）
- [[开源项目分析/AI编码工程化/AI编码质量体系-六层判定结构与落地路径|AI 编码质量体系]] — dsh-superagent 的 Gate/Eval 分层正是「判定由谁执行」的具体实现
- [[开源项目分析/阅读/DeepSeek-Super-agent架构-双层事件驱动与存算分离|DeepSeek Super-agent 架构]] — 本页这个原型的**架构原理**篇：双层/事件驱动/全双工/存算分离/Watchdog 五个模块 + 消融实验，并逐条对照原型源码（哪些已实现、哪些没有）
