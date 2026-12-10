---
title: ego-lite — 自带 AI 原生内核的浏览器
description: CitroLabs 的 ego lite：不是浏览器自动化库，而是自己就是那个 Chromium 的 agent 原生浏览器——内核级改造快照与标签页所有权，对外用「CLI 跑 JS + 一份 Skill」接入任意 agent，Space 隔离的是控制权而非数据
status: active
tags: [browser, automation, ai-agent, agent-tool, agent-skills, chromium]
related:
  - 开源项目分析/AI浏览器自动化/AI浏览器自动化赛道对比
  - 开源项目分析/AI浏览器自动化/BrowserSkill-复用真实登录态浏览器给Agent
  - 开源项目分析/AI浏览器自动化/Stagehand-AI浏览器自动化框架
  - 开源项目分析/AI编码工程化/Skill-Based-Architecture-项目级Skill编写方法论
  - Browser/浏览器多进程模型
---

# ego-lite — 自带 AI 原生内核的浏览器

> 仓库：<https://github.com/citrolabs/ego-lite> ｜ 官网：<https://lite.ego.app> ｜ 文档：<https://lite.ego.app/document/>
> 配套仓库：`citrolabs/ego-browser-benchmark-framework`（自测基准，9 Stars）｜ Skill（本机已装）：`~/.hermes/skills/ego-browser`
> 采集时间：**2026-12-10**，硬数据全部 GitHub API 实抓 + 本机实测；赛道对比见 [[开源项目分析/AI浏览器自动化/AI浏览器自动化赛道对比|AI 浏览器自动化赛道对比]]

## 一句话

**它是个浏览器，不是自动化库。** browser-use / Stagehand / Playwright / playwright-mcp 都是"桥"——去驱动别人那个浏览器；ego lite 自己就是被驱动的那个 Chromium，所以它能在内核里改快照质量、标签页所有权、原生绑定，并天然持有你已登录的全部账号。

## 项目总览

| 维度 | 评价 |
| --- | --- |
| 项目类型 | agent 原生桌面浏览器（Chromium 系）+ CLI harness + Agent Skill |
| 技术壁垒 | **高** — 壁垒在内核（闭源）而非仓库；开源的只是 CDP harness |
| 学习价值 | 中 — 值得学的不是代码，是"三层拆分"（内核 / CLI / Skill）与 Space 控制权模型 |
| 商业价值 | 高 — 免费浏览器做入口，赛道头部皆此模式 |
| 适合人群 | 想让 agent 用自己**已登录**账号干活、且不想被抢标签页的人；macOS / Windows 用户 |
| 核心创新 | 把"浏览器所有权"做成显式对象：标签页有 `openedBy`、Space 有 `ownership`、控制权可 `handOff` / `takeOver` |

## 硬数据（2026-12-10 实抓）

| 指标 | 值 |
| --- | --- |
| ⭐ Stars / Forks | 27,061 / 1,518（watch 58） |
| Open issues | 350 |
| 语言 / License | JavaScript / **MIT（仅仓库内容）** |
| 建仓 / 最近推送 | 2026-04-16 / 2026-12-09 → **8 个月 27K star** |
| Releases | **18 个**，2026-08-11 起，最新 v2.3.0（2026-12-08），周级节奏 |
| 仓库规模 | 291 个文件；`package/` 156、`plugins/` 46、`skills/` 16、`docs/` 12 |
| npm | **未发布**（`ego-browser`、`@citrolabs/ego-browser` 均 Not found），CLI 随 app 分发 |
| 浏览器本体 | **不在仓库里**，独立免费下载（闭源） |

## 三层结构：只有中间一层能审计

仓库里真正的东西只有三部分：

1. **CLI harness** — `package/ego-browser/src/`，42 个 `.ts` 模块逐个配 `.test.mjs`，rollup 打成单文件，自述为 "single-file build of the ego-browser CDP harness"。agent 实际执行的是 `ego-browser nodejs <<'EOF' … EOF`，**一次提交一整段 JS**（多步任务合成一轮，这是"token 少、快"的来源）。
2. **Skill** — `skills/ego-browser/SKILL.md`，同一份被 `plugins/scripts/sync-skills.mjs` 同步成 **6 种宿主格式**：`.claude-plugin` / `.codex-plugin` / `.cursor-plugin` / `.codebuddy-plugin` / `.qoder-plugin` / `.agents/plugins`，外加 `cordis.patch.yml`。仓库 topics 里明确写着 `hermes-agent`。
3. **内核** — 只有 `docs/` 下 6 篇写给内核的 requirement 文档（`native-snapshot-ref-requirement.md`、`native-sdk-lifecycle-requirement.md`、`native-bindings-api.md`、`native-javascript-dialog-requirement.md` 等），**实现闭源**。

> 关键认知：**Skill 本身不值钱**，任何浏览器都能配一份。护城河是那 6 篇文档描述的内核改动 + 第 1 层的一次性脚本执行模型。仓库的 27K star 衡量的是**产品体验**，不是可审查的代码量。

## Space 的真实隔离边界（本页最重要的一节）

README 把 "每个 agent 一个 Space" 当主打卖点，容易误读成"数据隔离 / 沙箱"。从本机 v2.2.1 guide + 源码 e2e 用例（`task-space.mjs`）看，**Space 隔离的是控制权与标签页，不隔离登录态**：

| Space 隔离什么 | 证据 |
| --- | --- |
| 标签页所有权 | Page 带 `openedBy: "agent" \| "user" \| "unknown"`；`release(label)` 把页面交还用户而不关标签，`adopt()` 收回 |
| 控制权 | `ownership: "user" \| "agent" \| "agentDelegatedToUser"`；`handOff()` / `waitForControl()` / `takeOverTaskSpace()`；e2e 专测"agent 拿不到控制权就一直等" |
| 页面预算与簿记 | 每个 Space 自己的 `p1 p2 p3` 命名空间与 page budget；`finish({ keep })` 结束本轮但可保留页面 |
| ❌ 登录态 / cookie / 存储 | **不隔离**。`profiles()` 原文："List browser profiles available **for new task spaces**" —— profile 是**建 Space 时选的**，同一 profile 下十个 Space 共享同一套 cookie |
| ❌ 存储分区原语 | guide 明确禁止推断 `context()`（Playwright 里那个才是 storage partition 单位），API 里没有 `storageState` |

**实际后果**：开 10 个 Space 并行抓 10 个需登录的站点——没问题，共享登录态正是卖点；但**不能**拿 Space 当安全沙箱（"让 agent 在 Space 里登小号、不影响主号"），那要换 profile。

## 核心设计：控制权交接是一等公民

- **人机接力协议化**：卡在验证码 / 登录 / 2FA 时调 `await task.handOff()`，结束本轮并告诉用户做什么；用户确认后 `takeOverTaskSpace(id)` 在同一 Space 续跑，不换 Space。
- **不换 Space 兜底**：guide 明文规定 "Never use a new TaskSpace to recover from a stuck, blocked, timed-out Page"——出问题在原 Space 里恢复，恢复不了就停下来问人。
- **一次脚本跑完**：区别于"调两条命令 → 看结果 → 再调两条"的 CLI 循环。这也是它对比传统 CLI 类工具宣称省 token 的机制来源。
- **不是 Playwright**：guide 明说 "It is not Playwright, even where names and options look similar。Do not infer `locator()` / `getByRole()` / `context()` / `expect()` / `route()`"。API 面 = TaskSpace / Page / FileChooser / mouse / keyboard，逃生门是 `page.evaluate()` 和 `page.cdp()`。
- **测试资产可观**：`scripts/real-browser-e2e/cases/` **45 个真实浏览器用例**（除 `index.mjs`），覆盖 OOPIF、shadow DOM、拖拽、下载、弹窗、wheel trap、键盘焦点、并行、ref 身份、viewport 溢出——这类"内核级行为"的用例集在同类仓库里少见。

## 上手（本机已实测）

```bash
ego-browser --version                 # 0.6.4.33 / chromium 158.0.8127.89 / node v26.13.0
ego-browser skill                     # 打印与安装版本匹配的 guide，结尾 `[ego-browser:skill] end of guide`
ego-browser import list                # 看可导入的 Chrome/Edge/Brave profile
ego-browser import --browser chrome --profile Default   # 继承登录态、cookie、扩展、书签
```

跑一段任务（Bash / Git Bash 有 heredoc；PowerShell 无 heredoc，必须写 `.mjs` 再用 `ego-browser nodejs -e "await import('file:///...')"`）：

```bash
ego-browser nodejs <<'EOF'
const task = await taskSpace("inspect example page");
const page = task.page("p1");
await page.goto("https://example.com");
console.log(await page.snapshot());
EOF
```

本机观察到的版本错位：**CLI 0.6.4.33 + guide v2.2.1，而最新 release 是 v2.3.0**——`ego-browser upgrade` 可补。首次启动会问是否迁移 Chrome 数据；数据本地留存，官方称采集仅限"是否设为默认浏览器"这类产品信号（**未独立验证**）。

## 潜在坑

1. **浏览器本体闭源** —— 你能审的只有 CDP harness。Snapshots 质量、Space 实现、原生绑定全在内核里，只能用不能看。
2. **平台限定 macOS / Windows**，Linux 在 roadmap → **不能用于 Linux 服务器或 CI 批量抓取**，那类场景该用 browser-use 或云浏览器。
3. **版本面在快速变动** —— 4 月建仓至今大版本 v1.2 → v2.3 已换三次，Skill guide 版本与 CLI 版本可以不同步（本机即如此）。
4. **Space ≠ 沙箱** —— 见上节。需要账号隔离就换 profile，且 profile 只能在建 Space 时选一次。
5. **厂商自测基准** —— README 的 "比同类快 47%~63%" 来自自家 `ego-browser-benchmark-framework`（31 个任务、自跑自判、9 Stars 且 2026-08 后无更新）。可当趋势，不可当独立评测。
6. **README 的竞品表是营销口径** —— 例如把"处理深层嵌套 iframe"归为对手必然失败的场景，属利益相关方陈述。

## 在赛道里的位置

它是**第四个范式**：前三派（确定性驱动 / SDK 编排 / 已登录真浏览器桥接）都在"驱动一个已有浏览器"，MCP 系是这些能力的标准化出口；ego lite 是**自带内核的 agent 原生浏览器**——把"复用自己的登录态 + 不打扰用户"从桥接层的纪律/协议问题，变成了浏览器自己的所有权模型。详细横向对比与选型见 [[开源项目分析/AI浏览器自动化/AI浏览器自动化赛道对比|AI 浏览器自动化赛道对比]]。

## 参考

- [[开源项目分析/AI浏览器自动化/AI浏览器自动化赛道对比|AI 浏览器自动化赛道对比]] — 本条赛道八家全景、三个旧范式与 ego 带来的第四个范式、选型建议
- [[开源项目分析/AI浏览器自动化/BrowserSkill-复用真实登录态浏览器给Agent|BrowserSkill — 复用真实登录态浏览器给 Agent]] — 最直接的对照：同样"复用登录态 + 不打扰用户"，它靠扩展 + 借用协议，ego 靠换掉浏览器
- [[开源项目分析/AI浏览器自动化/Stagehand-AI浏览器自动化框架|Stagehand — AI 浏览器自动化框架]] — 范式二代表，v4 已自研 CDP；对照"自研驱动层"与"自研整个浏览器"的层级差
- [[开源项目分析/AI编码工程化/Skill-Based-Architecture-项目级Skill编写方法论|SBA — 项目级 Skill 编写方法论]] — 解释"往 agent 装一份 SKILL.md + 配 CLI"为何成为统一分发方式
- [[Browser/浏览器多进程模型|浏览器多进程模型]] — 理解标签页所有权、OOPIF（ego 专门测了深层嵌套 iframe）、CDP 按 target 操作的底层前提
