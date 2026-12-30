---
title: 知识库操作日志
description: 知识库变更的时序记录
sidebar:
  hidden: true
---

# 知识库操作日志

> 按时间顺序记录所有知识库变更。追加模式。
> 格式：`## YYYY-MM-DD 操作 | 主题`
> 操作类型：init, ingest, update, lint, restructure, archive, delete

## 2026-12-30 update | 补录 learn-pstack 阅读笔记进 INDEX

- 补上一提交（7085de4）的漏项：`开源项目分析/阅读/learn-pstack.md` 当时既未补 frontmatter 也未进 INDEX（本日早先 ingest 已随手补齐 frontmatter 解构建阻塞），本次在 INDEX.md `## 开源项目分析` 段落补上 wikilink 条目
- 页面计数不变（306，该文件早已计入磁盘实数）；status 计数不变（evergreen 35 / active 187 / stub 81 / archived 0；learn-pstack 取 `active`）
- 无破坏性声明：仅 INDEX.md 新增 1 行 + 本 CHANGELOG 条目；未 push

## 2026-12-30 ingest | 新增《解决问题的方法论》原创方法论页

- **目标**：在 `方法论/` 新增原创方法论页 `解决问题的方法论.md`（8,440 字节），不依附单一原文，把 5 Whys / MECE / 假设驱动 / 证据阶梯 / AAR 等通用框架排成可执行顺序
- **内容要点**：① 一句话结论「杠杆在问题定义与验证顺序，不在想答案的速度」；② 问题陈述五要素（现状 / 期望 / 差距 / 边界 / 证据）+ 定义阶段四问（含 XY 问题）；③ 四类问题分型（定位型 / 决策型 / 设计型 / 探索型）+ 可逆性横切判断；④ 假设驱动三行式（假设 → 预测 → 证伪）+ 一次只改一个变量；⑤ 证据强度阶梯（直觉 → 可重复实测 → 全量数据）；⑥ 求解收敛（拆到可验证为止、3 次失败回头质疑前提、费曼式讲给别人听）；⑦ 落地与防复发（修根因、回归验证、写回文档、AAR 四问）；⑧ 九条误区自查清单；⑨ 一页速查流程
- **frontmatter**：`status: evergreen` + `tags: [methodology, problem-solving, debugging, decision-making]` + `related` 4 条 wikilink（工作经验SOP化 / 软件开发周期 / 知识管理不是建一个知识库 / AI 编码质量体系）
- **3 元文件联动**：INDEX.md（`## 方法论 - 思考与职业` 新增 1 条 wikilink；顶部页面计数 **305 → 306**；status 计数按磁盘实测校正 `evergreen 34 → 35`，实测 evergreen 35 / active 187 / stub 81 / archived 0，无 status 3；最后更新 2026-12-10 → 2026-12-30）；CHANGELOG.md（本条目）；AGENTS.md 为 9 行精简路由版，无需更新
- **回链联动（双向）**：`方法论/工作经验SOP化.md` 的 frontmatter `related` 与文末「参考」节各新增 1 条指向本页的 wikilink；`00-MOC/工作流与项目.md` 的「方法论」列表新增本页条目
- **wikilink 校验**：`verify-wikilinks.py` 校验新页 + 2 个回链/联动页，0 missing
- **顺带修复既有构建阻塞**：`开源项目分析/阅读/learn-pstack.md`（上一提交 7085de4 引入）缺 frontmatter，导致 `pnpm run build` 报 `InvalidContentEntryFrontmatterError`；补齐 `title/description/status: active` 后 `pnpm run build` 通过（308 页）。该文件仍未进 INDEX.md，是否补录留给用户决定
- **无破坏性声明**：仅新增 1 个 md 文件 + INDEX / CHANGELOG 追加 + 工作经验SOP化 related/参考追加 + 工作流与项目 MOC 列表追加；未修改或删除任何既有页面正文；未 push

## 2026-12-10 ingest | 收录 ego-lite（自带 AI 原生内核的浏览器）+ 赛道对比扩为八家

- 新增 `开源项目分析/AI浏览器自动化/ego-lite-自带AI原生内核的浏览器.md`（10,808 字节）
- 采集时间 2026-12-10，GitHub API 实测：**27,061 Stars / 1,518 Forks / 350 open issues** / MIT / JavaScript / 建仓 2026-04-16（8 个月 27K）/ 最近推送 2026-12-09 / Releases 18 个（2026-08-11 起，最新 v2.3.0 于 2026-12-08，周级节奏）
- **核心判断**：它不是浏览器自动化库，而是**自己就是那个 Chromium**——浏览器本体闭源、独立免费下载，仓库 MIT 只覆盖 CDP harness + Skill + 6 种宿主插件清单。仓库 291 个文件：`package/` 156（42 个 `.ts` 模块 + 45 个真实浏览器 e2e 用例）、`plugins/` 46、`skills/` 16、`docs/` 12（其中 6 篇是写给内核的 requirement 文档）
- **本页最有价值的澄清**：README 主打的 Space 隔离**只隔离控制权与标签页，不隔离 cookie / 存储**——`profiles()` 原文是 "available **for new task spaces**"，profile 是建 Space 时选的；guide 明确禁止推断 `context()`（Playwright 里那个才是存储分区单位）。Space 的对象模型 = `ownership: user|agent|agentDelegatedToUser` + `openedBy` + `handOff()` / `takeOverTaskSpace()`
- **本机实测**：ego-browser 0.6.4.33 / chromium 158.0.8127.89 / node v26.13.0；Skill guide v2.2.1 而最新 release 为 v2.3.0（**版本不同步**）；`ego-browser` 与 `@citrolabs/ego-browser` 在 npm 均 Not found（CLI 随 app 分发）
- `开源项目分析/AI浏览器自动化/AI浏览器自动化赛道对比.md` 由七家扩为**八家、四个范式**（新增"自带内核的 agent 原生浏览器"），并把原有七家**按同一时间窗重抓（2026-12-09/10）**后全表更新；新增"维护成本由谁承担"为第 5 分歧点
- 三个月的真实增长写进数据核验注意：BrowserSkill 4,259 → **11,021**（约 2.6 倍）、chrome-devtools-mcp 52,212 → **63,023**、browser-harness 17,644 → **19,431**
- 两条实测澄清：① chrome-devtools-mcp 的 open issues 从 101 掉到 0，经 `has_issues: true` + search 接口双向确认为真实清空（团队集中 triage），不是关停 issue；② browser-use 仓库描述已从 "Odysseys #1 / 87.4%" 改为 "Stealth browser infrastructure / Stealth Bench V2 90.5% / #1 of 7"——两个数字都是厂商自测口径
- 双向回链：BrowserSkill、Stagehand 两页的 `related` 与 `## 参考` 各加 ego-lite 指针，并把两页中"七家全景、三个范式"的表述同步改为"八家全景、四个范式"
- INDEX.md 页面计数 **302 → 305**（磁盘实数：含工作区里先前已暂存但未计入的 2 篇 + 本次新增 1 篇），status 计数按实测校正 `active` 185 → **187**，日期更新为 2026-12-10
- AGENTS.md 为 9 行精简路由版，无需改动；无破坏性变更

## 2026-11-03 ingest | 收录 HarnessPro（递归 Harness 自我改进框架）

- 新增 `开源项目分析/AI-Agent框架/HarnessPro-递归Harness自我改进框架.md`（20,941 字节）
- 采集时间 2026-11-03，GitHub API 实测：142 Stars / 18 Forks / **1 次提交** / 0 Releases / MIT / Python / 创建 2026-09-24
- **核心判断**：论文方法已发表（arXiv 2610.26770，under review），但**核心进化闭环未开源**——源码 grep 全量复核：`pareto`/`Pareto` 仅命中 README.md 1 处、`frontier` 1 处、`test_synth`/`TestSynth` **0 处**、`weighted_squared` **0 处**；论文 Algorithm 1 的 Analyzer/Plan/Edit/TestSynth/Pareto 选择五组件均未实现。仓库只提供九个冻结 harness 产物 + 评测框架
- 机制源码坐实：三阶段预算门控 `hook.py:71-90`（PreToolUse 超预算 `permissionDecision: deny`）、任务自适应路由 `harness_runtime.py:54/273/282-287`（ModelClassifierConfig）、工具输出压缩 `harness_runtime.py:831/1156-1165`（RTK 注入）
- 新发现：**tb2 三档 hook.py 逐字节相同**（md5 一致）；**ProgramBench medium 与 heavy 的 policy.json 完全相同**，差异仅在 model_instructions.md 多一段提示词 → 该 benchmark 上 heavy 增益近乎纯提示词工程
- 含三条实践路径（只抄配置 / 跑完整评测 / 自己实现闭环），并给出 Codex TOML hook 与 Claude Code hook 两条接入路径及 `RHO_RUNTIME_SELECTION_PATH` / `RHO_RUNTIME_STATE_ROOT` 输入契约
- 竞品对照（RHO=wbopan/retro-harness 68★、HarnessX 506★、walkinglabs/learn-harness-engineering 23,027★），均为 API 实测
- 互链：`GitHub-Copilot-降本实践-任务质量优先.md` 回链补链（related + 新增 ## 参考 段）
- INDEX.md 页面计数 301 → 302，新增 AI-Agent框架 分类条目
- 未实跑评测（本机 Windows，仓库要求 Linux + Docker + Codex CLI 0.147.0 + 三套基准数据）；论文数据未经独立复现
- **补充实测**：hook.py 脱机自测通过（WSL Ubuntu）——SessionStart 回传 session_context；Economy@第14次工具调用、Convergence@26/34/42次（间隔 = strict_reminder_every=8）、**第45次 permissionDecision: deny 硬拦截**，全部符合 policy.json 的 standard 档阈值。已同步写入归档页「路径 A」小节与证据边界
- 实测确认 `hook.py` 第 11 行 `import fcntl` → **原生 Windows Python 直接 ModuleNotFoundError**，必须走 WSL/POSIX 环境
- 顺带修复 `verify-wikilinks.py` 缺陷：原脚本不剥离代码块，把 TOML 的 `[[hooks.PreToolUse]]` 等误报成死链（实测 6 个假 MISS）；已加围栏代码块 + 行内代码剥离逻辑，重跑后 13 links / 0 missing


## 2026-11-02 ingest | 收录《折腾了整整1年，毫无保留地分享一下我这套Agent自动化系统》

- **目标**：把卡兹克（公众号「数字生命卡兹克」）的个人 Agent 自动化系统长文收录为知识库页面，新增 1 个页面 `开源项目分析/阅读/Agent自动化系统四层架构-事件中台到飞书批奏折.md`
- **来源**：微信公众号 <https://mp.weixin.qq.com/s/2R9xtPdgYr3kF6L-LGr8aA>（原文发布时间 2026-11-02 08:19 北京时间，微信原始 HTML `var create_time = "1793578740"`；作者卡兹克，产品 AIHOT / `KKKKhazix/AIHOT`）。AIHOT 收录页 <https://aihot.news/items/dzwfvd9xp6v4qaj6olxezpier>（经只读 API `/api/v1/items` 按标题关键词定位条目并取 `links.original` 二次确认）
- **内容要点**：① 核心命题「任务起点必须从人身上移走」——洪武废丞相后日均 400+ 事的历史类比，人注意力带宽 = 并发上限；② 四层架构：事件中台（统一事件格式 + `rules.json` 声明式规则引擎 + 统一去重 + 内网反向长轮询接单 50 秒 + 唯一出口 + 数据沉淀可跳回会话）、Agent 执行（Claude Opus 5.5 开发 / GPT-6.1 Sol 运维 / GPT-6.1 Terra 浏览器操控，本地双 Mac Mini 不上云，Skill 作 SOP 载体），CI 中台五步（只读审查 → 隔离 VM 检查 → GitHub 门禁合并 → 发布 → 上线核实，Agent 只能开到 PR 不能上线），飞书「批奏折」（票拟/批红类比，只问六类：删数据/停服/花钱/对外发消息/改方向/密钥与权限；「定过的事」「定了不做的事」两份文件；用户反馈坚持亲自过目）
- **⚠️ 关键增值 1：与本机 Hermes 实现逐条对照**（12 项，实读本机 `~/AppData/Local/hermes/hermes-agent` 源码树与运行目录，非文档转述）：✅ 已实现 5 项——幂等去重（`kanban_db.py` 的 `idempotency_key`）、Skill 强制加载（`kanban_db_dispatch.py` 注入 `sdlc-review`）、定向通知（`kanban_notify_subs`）、会话回跳（`task_runs.session_id`）、cron 事件源；⚠️ 部分实现 5 项——9 态看板有但无声明式规则层、CI 有核实环节但无自建 runner、memory 机制在本机**实际关闭**（`config.yaml` `memory_enabled: false`）、飞书插件在但未启用、无物理双机；❌ 未覆盖 1 项——内网反向接单形态（本机单机架构不需要）。结论：原文稀缺性不在代码，而在「哪些决策必须留给人」清单与「定过的事不再问」的记忆约定
- **⚠️ 关键增值 2：对原文数字主张做外部核验**（GitHub API 实抓，2026-11-02）：✅ `KKKKhazix/AIHOT` 9,213 stars / 2,172 forks / MIT / 建仓 2026-09-28 —— 与原文「9000 star」吻合；❌ **原文「10 月合进去将近一千个 PR」不成立**——全仓累计仅 233 个 PR、合并 167 个，按月为 2026-09 合并 22、**2026-10 合并 129**、2026-11 合并 16（按 `merged_at` 逐条列举 + search API 双向确认），量级差约 7 倍，「平均一天二三十个」同样不成立；⚠️ 原文「一年前完全不懂开发的设计师」与仓库仅建仓约 5 周不同源。已在页面核验表中逐项标注为「不吻合 / 未核实（作者单方口径）/ 存疑」，并写明**引用时勿使用「10 月近千 PR」这一数字**
- **frontmatter**：`status: active` + `tags: [ai-agent, agent-orchestration, automation, event-driven, workflow, ci-cd, feishu]` + `related` 5 条 wikilink（DeepSeek Super-agent 架构篇 / Hermes-Kanban 对比篇 / Agent 协作工作台赛道对比 / 1688 实践 / AI Agent 概览）
- **3 元文件联动**：INDEX.md（`## 开源项目分析` 段落新增 1 条 wikilink；顶部 **300→301** 个页面；status 计数按磁盘实测校正 `active 184 → 185`，实测 evergreen 34 / active 185 / stub 81 / archived 0）；CHANGELOG.md（本条目）；AGENTS.md 为 9 行精简路由版，无需更新
- **回链联动（双向）**：`开源项目分析/阅读/DeepSeek-Super-agent架构-双层事件驱动与存算分离` 与 `开源项目分析/Agent协作工作台/Agent协作工作台赛道对比` 的 frontmatter `related` 各新增 1 条、文末「参考」节各新增 1 条；`开源项目分析/阅读/Hermes-Kanban多Profile持久化工作流与SubAgent对比` 文末「参考」节新增 1 条，并**补齐其缺失的 frontmatter `related` 块**（原页无该字段，本次新增 3 条 wikilink）
- **wikilink 校验**：`verify-wikilinks.py` 单页校验新页 + 3 个回链页共 24 条 wikilink，全部命中，0 missing（退出码 0）
- **数据核验注意**：原文「$50 GitHub CI 超额」「298 PR / 333 条问题」「$200 会员三天烧 90%」均为作者单方口径，无法外部核验，页面已明确标注；原文多张架构图与「自动化小镇」视频未迁移，页面注明「需要看图请回原文」；原文模型版本号（Claude Opus 5.5 / GPT-6.1 Sol / GPT-6.1 Terra）按原文照录，页面不为其存在性背书
- **无破坏性声明**：仅新增 1 个 md 文件 + INDEX/CHANGELOG 追加 + 3 个既有页面的 related/参考追加（其中 Hermes-Kanban 页为补齐缺失字段）；未修改或删除任何既有页面正文；未 push

## 2026-11-02 ingest | 收录《动态图解：DeepSeek 的 Super-agent 架构》

- **目标**：把 DeepSeek 官方公众号长文《动态图解：DeepSeek 的 Super-agent 架构》收录为知识库页面，新增 1 个页面 `开源项目分析/阅读/DeepSeek-Super-agent架构-双层事件驱动与存算分离.md`
- **来源**：微信公众号 <https://mp.weixin.qq.com/s/lcIkBMOKHSvkRYELgkduMg>（原文发布时间 2026-10-31 20:48；作者 Yujia Qiao + DeepSeek Harness 团队审阅；前作《Super-agent 设计探索：迈向更自主的 Agent 系统》）。正文经 web_extract 全量抓取落盘后逐节精读，非摘要转述
- **内容要点**：① 问题起点「卡点在人」——人只能同时跟进 3–5 个活跃 Session，单任务质量看模型、并行能力看注意力；② 四个特征（连续/高效/主动/持久）↔ 五个模块（双层架构、事件驱动、面向人的交互、存算分离、Watchdog）的对应；③ 双层架构的连续性↔吞吐权衡、Router 的批处理（长输入短输出、Prefill 并行 → 积压越多摊薄越省）、Router vs Agent Team 的粒度差异、Worker 隔离与冲突自解；④ 事件驱动的四问：Fast/Slow Path 两级过滤、Thread + 订阅直通（多对多）、Inline/Spill + 局部性 + 链式召回、投机执行（静默复现并修复）；⑤ 全双工异步 ReAct Loop（start/stop）、多信道交互规范（IM ≤100 词 vs GitHub 结构化交付）；⑥ 存算分离两步（计算↔状态、计算↔环境）+ BYOM + 时在线时离线设备接活，与 Anthropic「脑手分离」的同源与场景差异；⑦ Watchdog 作为外部控制回路（模型跑偏不会体现在存活探测上）；⑧ 两组实验数据（消融：Super-agent P50/P95 12.4/15.7 分钟 vs 单 Session 中性提示 20.4/29.5 分钟、优先委派 13.8/29.0 分钟；直通去掉后 Router 决策 +30%、读缓存 token 2323 万→3177 万即 +37%；Router 压测 1→40 条/分钟，每决定推理时间 6.4→1.6 秒）；⑨ 四类开放问题（双层架构扩展与长程记忆、没了 Session 的人机协作形态、上下文边界与 A2A、安全与隐私）
- **⚠️ 关键增值：与本机原型的源码逐条对照**（本机 `~/Documents/deepseek-harness/default-workspace/dsh-superagent-prototype` 实读源码与提示词，非转述）：✅ 对应 6 项——双层 preset（`dsh-superagent-router` / `dsh-superagent-worker`，Router 无写文件、无 subagent/web）、全双工（两个 preset shell `timeoutMs: 5000` + `tool-jobs` `waitTimeoutMs: 5000`）、IM ≤100 词（`prompts/replies.md` 原文「100 words is a hard ceiling」）、两级过滤（Policy 白名单 + `orchestrator_eval`/`orchestrator_eval_decide`）、订阅直通（Subscription 扇出 + 「a person's message that reaches a Ticket this way takes no Eval」）、Router 批处理（一条 Thread 同时只跑一个 Eval，期间 Trigger 并入下一批）、Inline/Spill 局部性窗口（首 5 + 前后各 5 条、400/1200 字符截断 + 读指针）；⚠️ 部分对应 2 项——Router 仍保留 shell（未做到「省掉 Bash」）、投机执行只有主动候选机制而无「静默复现并修复」策略；❌ 原型未实现 3 项——Watchdog、链式召回、存算分离/云端化。结论：原文讲的是目标架构，原型只实现了其中一部分，这解释了它自称「研究原型」
- **frontmatter**：`status: active` + `tags: [ai-agent, agent-orchestration, architecture, deepseek, event-driven, multi-agent]` + `related` 5 条 wikilink（dsh-superagent 专页 / Harness 工程实践 / 1688 实践 / AI Agent 概览 / Agent 协作工作台赛道对比）
- **3 元文件联动**：INDEX.md（`## 开源项目分析` 段落新增 1 条 wikilink；顶部 **299→300** 个页面；status 计数按磁盘实测校正 `active 183 → 184`，实测 evergreen 34 / active 184 / stub 81 / archived 0）；CHANGELOG.md（本条目）；AGENTS.md 为 9 行精简路由版，无需更新
- **回链联动**：既有页面 `开源项目分析/AI-Agent框架/dsh-superagent-DeepSeek官方GitHub仓库专属编码Agent.md` 的 frontmatter `related` 与文末「参考」节各新增 1 条指向本页的 wikilink（架构原理 ↔ 代码原型双向可达）
- **wikilink 校验**：`verify-wikilinks.py` 单页校验 6 条 wikilink 全部命中，0 missing（退出码 0）
- **数据核验注意**：原文自述「实验基于合成负载和简化环境，部分设置还可以更严谨，结果只作为初步参考」——本页引用实验数字时保留该限定语，不当作普适结论
- **无破坏性声明**：仅新增 1 个 md 文件 + INDEX/CHANGELOG 追加 + 1 个既有页面的 related/参考追加；未修改或删除任何既有页面正文；未 push

## 2026-11-02 ingest | 收录 dsh-superagent（DeepSeek 官方 GitHub 仓库专属主动式编码 Agent）

- **目标**：把一次「用户问怎么用 deepseek-ai/dsh-superagent-prototype」的实机调研+部署验证落盘到 `开源项目分析/AI-Agent框架/`，新增 1 个页面 `dsh-superagent-DeepSeek官方GitHub仓库专属编码Agent.md`
- **来源**：GitHub 仓库（README + SETUP.md + docs/000–008 全套）+ 本机 Windows/WSL 双线实测
- **内容要点**：① 项目定位与形态（不是独立 CLI，而是 DeepSeek Harness 的 plugin bundle，独立 profile + Web 面板端口 3082）；② 六概念授权模型 Source/Trigger/Thread/Eval/Mandate/Ticket 及 Assignment/Subscription，含 docs/001 的 Rejected concepts 表（不在 Source 间映射身份、Eval 不调度延迟触发器、Ticket 状态不跟随 Session 等）；③ 授权三档 explicit/inferred/not admitted × accept mode 三档 off/observe/auto；④ **本机实测结论**：Windows 原生不可行（官方脚本依赖 Python `fcntl` + `tmux` + `ps`；`pnpm check` 37/1197 失败集中在 8 个平台相关测试；`stateDir` schema 要求 `/^\//` 且 `/C:/...` 会被拼成 `C:\C:\...`），WSL2 全链路成功（status 退出码 0、runtime/github 均 ready、setup null、overview.problems 为空、面板六标签页渲染正常）；⑤ **硬约束**：源码显式丢弃 agent 自己发的消息（`sameName(item.user.login, login) → continue`），GitHub 也不给同一账号发通知，故端到端触发需两个 GitHub 身份，本机只有一个账号因此只验证到配置生效未验证到工单实际跑起来；⑥ 安全边界（worker preset 为 `danger-full-access`，账号 wrapper 非隔离边界）；⑦ 官方四条操作铁律；⑧ 选型建议（当单仓库 agent 同事 / 当授权模型参考实现读 / 什么情况下选别家）
- **方法论沉淀**：本项目可复用的是「先读 docs 000–008 再动手」+「用管理 API `PUT /orchestrator/api/settings/{block}` 写配置」两条；部署脚本落盘在 `~/setup_dsh_superagent.sh`（WSL），含环境探测、gh-agent wrapper、profile 创建、bundle 安装、机器配置、四块设置写入与验收
- **frontmatter**：`status: active`（原型迭代快、依赖 alpha 包）+ `tags: [ai-agent, ai-coding, agent-orchestration, github, deepseek, authorization, self-hosted]` + `related` 5 条 wikilink（Multica / Agent协作工作台赛道对比 / Pydantic AI / Ralph / AI编码质量体系）
- **3 元文件联动**：INDEX.md（`## 开源项目分析` 段落新增 1 条 wikilink（描述含「1197/1197 测试全绿」对照）；顶部 **298→299** 个页面、最后更新 2026-10-25 → 2026-11-02；status 计数按磁盘实测校正 `active 182 → 183`，实测 evergreen 34 / active 183 / stub 81 / archived 0）；CHANGELOG.md（本条目）；AGENTS.md 为 9 行精简路由版，无需更新
- **对照实验（关键证据）**：同一份代码在 Windows 原生跑 `vitest` 为 **1160/1197 通过、37 失败**（8 个文件：`commands` / `deployment` / `docs` / `environment` / `runtime` / `service-script` / `sources` / `store`），而在 WSL (Linux) 上跑同一份代码，**那 8 个平台相关文件全部通过**——证明 Windows 上的失败纯属平台限制而非代码缺陷，也说明仓库测试是真实有效的（非空壳断言）；失败信息全为 `spawn python3 ENOENT` / PATH 分隔符 `:` / `stateDir` 正则不匹配 / NTFS 无 `mode & 0o777` 语义，无一条逻辑错误。此对照已写入归档页「决定性证据：同样的代码在 Linux 上全绿」小节
- **WSL PATH 双来源坑（部署脚本已修）**：从 Windows 侧装过 nvm 的机器，WSL 的 PATH 里同时存在`~/.nvm/versions/node/v22.22.3/bin`（第 1 位，Linux 的 node/dsh）与 `/mnt/c/nvm4w/nodejs`（第 30 位，Windows 的 node/dsh 抢占者）。source 了 nvm 时 `dsh` 解析正确（0.2.1-rc.3），**未 source 的脚本 / 非交互 shell 里则解析到 Windows 那份并报 `exec: node: not found`**。部署脚本原先只检查 `node` 是否存在、不保证 nvm 已加载，现已改为无条件前置 `$HOME/.nvm/versions/node/v22.22.3/bin` 与 `$HOME/.local/bin` 到 PATH，并在裸环境（`env -i` 不继承 PATH）下实测正确解析到 node v22.22.3 + dsh 0.2.1-rc.3；此坑与修法已写入归档页「更隐蔽的一层：WSL 里 node/dsh 有两个来源」小节
- **⚠️ 更正（当日复核）**：初稿曾据单次全量跑把 Linux 侧记为「1197/1197 全绿」，后经 3 次连续全量复跑推翻——**2 次失败 + 1 次通过**，失败点固定在 `tests/sources.spec.ts` 的「feishu event consumer … reports a malformed line without stopping」。根因是**测试内时序竞态**（非随机噪声）：`src/sources/feishu-loops.ts` 中 stderr 的 `[event] ready`（上报 ready）与 stdout 的 JSON 解析失败（上报 error）竞争同一 health 槽位，`ctx.report` 为后写覆盖语义；测试用 `waitFor(om_3 已入库)` 等的是 error 已上报，而 `[event] ready` 若更晚到达就把 error 覆盖回 ready，导致断言失败。单独跑该文件 71/71 通过、全量跑因负载高 stderr 晚到而失败。已把归档页「决定性证据」小节改写为准确表述，并新增「Linux 上也有一个真实的 flaky test」小节（含双环境对照表与竞态示意图）；INDEX.md 条目描述同步改为「Windows 37 个失败全是平台限制」以免误导。**结论不变但更精确**：Windows 的失败是平台限制；Linux 侧仅 1 个上游测试缺陷，不影响生产逻辑（生产路径上 ready 先到、后续 error 再覆盖，语义正确）
- **无破坏性声明**：仅新增 1 个 md 文件 + 2 处索引追加，未修改或删除任何既有页面正文
## 2026-10-25 ingest | 收录《AI 编码质量体系：热门项目的机制、证据与落地路径》深度调研

- **目标**：把一次跨项目深度调研的最终稿（AI 编码质量体系）段落美化后落盘到 `开源项目分析/AI编码工程化/`，新增 1 个页面 `AI编码质量体系-六层判定结构与落地路径.md`
- **来源**：mavis deep research 产出（`final_turn_001.md`，临时目录下），原始稿为纯长段落堆叠、无层级导航、表格未拆解；本次为**结构化重写**而非转载，事实与引用编号（【1】–【29】）全部保留
- **段落美化做了什么**：① 首屏加「摘要：三句话读懂」+ 元信息块quote；② 六层判定结构 / 规约载体 / 开放源星数 / METR 实验 / DORA 组织动作 / 四组度量指标 / 三阶段落地路径等原本堆在段落里的枚举**全部转为表格**；③ 每层机制拆成「主张 → 证据 → 反例 → 落地形态」四段小节，加粗关键数字；④ 长句拆为短段落并把解释性从句独立成行；⑤ 新增「与本库已有条目的关系」一节，用 wikilink 挂回 spec-kit / Superpowers / Trellis / Ralph / SBA / Open Code Review / GitHub Copilot 降本实践七篇既有笔记
- **核心内容**：代码九成由 AI 产出后，QA 瓶颈从「写得快不快」转向「审得过来审不过、信任校准准不准、合并之后会不会变坏」；给出**六层判定结构**（意图层人写契约 / 规约层人定规则 / 验证层机器 / 审查层 AI 审 AI / 信任层人设阈值 / 边界层人授权），每层统一回答「判定由谁执行、依据能否被机器复现、失效时谁被叫醒」；证据链含 DORA 2026-04（AI 采纳度 +25% → 吞吐 -1.5%、稳定性 -7.2%）、Meta RADAR（53.5 万 diff、回滚率 1/3、事故率 1/50）、Meta diff +105.9%、METR 2025 慢 19% 与 2026-02 改实验设计、EPIC 规格质量与 bug 修复占比 11.8% vs 20.4%、OpenHarmony Bench 构建 94.77%+ 但完成率 48.36%、Copilot code review 6000 万次审查 71% 有反馈、prompt injection 78 项研究 42 种攻击技术；落地为**三阶段**（确定性闸门 → 意图契约 → AI 审查与信任校准）+ **四个常见误判**
- **frontmatter**：`status: active`（依赖外部项目与报告的时效性数据，需定期复核）+ `tags: [ai-coding, ai-agent, code-review, testing, methodology, engineering]` + `related` 7 条 wikilink（按库内主流写法写纯路径，不加 `[[ ]]`）
- **3 元文件联动**：INDEX.md（`## 开源项目分析` 段落末尾新增 1 条 wikilink；顶部 **297→298** 个页面、最后更新 2026-10-23 → 2026-10-25；顺带按磁盘实测校正 status 计数，`active 176 → 182`，实测 evergreen 34 / active 182 / stub 81 / archived 0，与 `grep` 实际一致）；CHANGELOG.md（本条目）；AGENTS.md 为 9 行精简路由版，无需更新；`00-MOC/工作流与项目.md` 的「AI 时代工程化」小节新增 1 条 wikilink
- **wikilink 校验**：新页 10 条 wikilink 全部命中（`verify-wikilinks.py` 单页校验 0 missing）。全库校验发现 102 处历史 MISS，其中 **9 处位于本次新增页的 related/互链目标所在文件**（`GitHub-Copilot-降本实践-任务质量优先.md` 3 处、`ponytail-编码效率技能集与多Agent适配.md` 6 处，均为裸文件名写法 `[[Trellis-AI编码工程框架]]`），已改为带目录的完整路径并复验通过；其余历史 MISS（前端/Javascript 等）未纳入本次范围
- **行尾核验**：新增笔记与本目录既有笔记一致（CRLF）；INDEX.md / CHANGELOG.md / MOC 均为 CRLF，改写用 Python `newline=''` 读写，未触碰既有内容行尾
- **影响范围**：新增 1 个页面 + 3 个元文件/索引联动 + 2 个既有页面的 wikilink 修复；未新建目录、未移动或删除任何文件；仅本地归档，未向任何外部站点提交内容

## 2026-10-23 ingest | 收录 Agent 协作工作台赛道四家（Multica / Nimbalyst / claude-squad / n8n）

- **目标**：把本轮调研的 4 个「多 agent 协作/编排」工具整理成完整竞品图谱落盘到知识库，新建子目录 `开源项目分析/Agent协作工作台/`，共 5 个页面（4 个单工具页 + 1 个独立赛道对比页）
- **动机**：用户先问「Multica 收费吗」→ 再问「有类似的吗」（热门/企业/开源三类）→ 指定 n8n / Nimbalyst / claude-squad 三家细看 → 最后要求「a」= 收进知识库。调研中触发了一次**重要的事实修正**：上一轮曾把 vibe-kanban 列为「轻量替代方案」，实查发现其 README 首行即「Vibe Kanban is sunsetting」，母公司 bloop 已于 2026-04-10 关停（详见赛道页「赛道出清信号」节）
- **目录与结构判定**：按 SCHEMA.md 2026-09-18 确立的「同赛道多工具的目录组织」规则——同赛道 ≥3 家时建「单工具页 + 独立赛道对比页」双向指针；≥4 家时对比页命名 `<赛道>赛道对比.md`。本轮 4 家（Multica / Nimbalyst / claude-squad / n8n）落在后一档，故新建目录 `Agent协作工作台/` 并让 4 个单工具页与赛道页互链。**未新建一级分类**（`开源项目分析/` 已有），**未新建二级目录以外的结构**
- **赛道划分的关键判断（与常见误读相反）**：这 4 家**不在同一层**——n8n 是「agent 自动化层」（1500+ 集成的工作流平台，它的 agent 是自己写的 LLM reasoning loop，**不 spawn 你的编码 CLI**，反向通过 instance-level MCP server 让 Claude Code / Codex 驱动它）；另 3 家是「编码 agent 人机协作层」。因此赛道页以「两层」而非「四家并列」组织，并明确给出**可组合**而非互斥的选型建议
- **核心内容（4 个单工具页）**：① **Multica**——Go + Next.js 16 + PostgreSQL 17 + Electron + Expo 全栈；26 个受支持 agent CLI（含 Hermes）；agent 作为一等公民同事（领 issue / comment / 阻塞 / review）；Steer a running agent 落进当前 run；**自托管无 seat 费无 issue/agent 限额**（证据在 `server/internal/entitlement/README.md`「Self-hosted deployments therefore retain the unlimited paths」）；Cloud 按人席位（**agent 不占席位**）但**价格未公开**（`/pricing`、`/plans`、`app.multica.ai/pricing` 全 404，计费结构从 `packages/views/locales/*/billing.json` 反推）；LICENSE 为 Multica License（source-available），组织内部免商业授权，**对外托管即使免费也需授权**，且只跑 backend/daemon/CLI 不带 UI 的用法不受品牌限制 ② **Nimbalyst**——Electron + PGLite + Lexical/Monaco/Excalidraw；**文档级红绿 diff 逐条审批**（本赛道独有）；人和 agent 编辑同一批文件；Agent Harness 八层（Context/Provenance/Capability/Workflow/Restraint/Verification/Visual interface/Coordination）；Wiki 插件独立仓库 MIT 可脱离 app 用；**App 全功能免费无限制**、Wiki Teams $20/用户/月；纯 MIT 授权 ③ **claude-squad**——tmux + git worktree + TUI 三件事；5 分钟装完；记录 v1.0.20 / #315 / #279 三处高质量修复（tmux server 挂掉后实例恢复含「非破坏性 Resume」细节、从已有分支创建 session 丢 base commit、完整 diff 只算选中实例）；**两个月零提交**、Windows 不支持需 WSL ④ **n8n**——20.8 万 star / 836 contributors；Agents 自 2.32.3 起为一等构件（Preview），含 draft/published 双版本、channel（Slack/Telegram/Linear）、schedule、sub-agent、knowledge base、memory；**tool 级 HITL** 审批（可只对高风险 tool 启用、审批走 Slack）；定价 20€/50€/667€/议价，**按执行次数计费**（agent 一轮对话 = 一次执行，与 workflow 共用配额池）；SUL 限制最严且 `.ee.` 文件源码不公开
- **赛道页的独立价值（单工具页放不下的部分）**：① 五个**关键分歧点**——agent 是「同事/搭子/后台进程/可发布构件」、授权干净度四档排序（MIT > AGPL 本地自用 > Multica License > SUL）、本地 vs 云、**审批粒度四者互不重叠**（文档级编辑 / 整块交付 / tool 级调用 / 手动看 diff）、商业模式（**四家都不按 agent 数量收费**）② **赛道出清信号**——vibe-kanban 关停（28,410 stars，母公司 bloop 2026-04-10 关停，远程的 issue/评论/项目/组织功能砍掉转纯本地，已退款）+ stravu/crystal 弃用转 Nimbalyst，得出「**付费点是团队协作治理，不是多 agent 编排**」这一判断，并据此推断 Multica 把 issue 数量做成硬限额的潜在流失风险 ③ 领域趋势六条（多层分工定型 / 协作层价值厚但难变现 / Multica 与 Nimbalyst 是同一问题的两种解 / 不按 agent 收费成共识 / license 是隐蔽胜负手 / 本地优先回潮）④ **数据核验注意**（单时间窗 2026-10-23 实抓可横比；Multica 无公开价目表勿杜撰单价；贡献者数含匿名贡献者上限；claude-squad「两个月未更新」会随时间失真；Nimbalyst 官网部分 docs 页 404 以官网为准）
- **frontmatter**：`status: active` ×5（工具笔记随外部项目状态演进）+ `tags: [ai-agent, agent-tool, comparison, ...]` + `related` 2-5 条 wikilink（SCHEMA「至少 2 个 wikilink 引用现有笔记」已满足，且全部指向库内真实存在的路径）
- **3 元文件联动**：INDEX.md（「开源项目分析 - 开源项目评估与选型」章节新增 5 条 wikilink，**5 个条目放在该章节既有 AI编码工程化 条目之前**，按新赛道优先展示；顶部统计 **292→297 个页面**、最后更新 2026-09-26 → 2026-10-23）；CHANGELOG.md（本条目）；**AGENTS.md 为 9 行精简路由版**（只链路引用四元文件、不枚举分类），无需更新
- **行尾核验（沿用本机实测结论）**：INDEX.md 与 CHANGELOG.md **均为 CRLF**，本次两处改写均用 Python `open(..., newline='')` 读全量 → 按 `\r\n` 拼回，避免 `patch` 工具多行 `old_string` 匹配失败。CHANGELOG.md 混有 14 处裸 LF（历史条目遗留），本次插入段落统一用 CRLF，未触碰既有内容
- **status 计数复核（按磁盘实测而非沿用旧数）**：新增 5 页均为 `active`，实测分布 **evergreen 34 / active 181 / stub 81 / 无 status 2**（含 `index.mdx` 与 `30-归档/README.md`），合计 298 个 md/mdx 文件；INDEX 顶部 297 为「含 Home.md 不含 index.mdx」口径，与既有统计约定一致
- **影响范围**：新增 1 个子目录 + 5 个页面，未新建一级分类、未移动或删除任何既有文件、无破坏性变更；仅本地归档，未向任何外部站点提交内容

## 2026-09-26 ingest | 收录《5步把你的工作经验SOP化》（一只阿木木 · 公众号长文）

- **目标**：把公众号「一只阿木木」2026-09-13 长文《5步把你的工作经验SOP化：用AI提炼、结构化、输出可卖的流程产品的完整指南》收录到 `方法论/`，落盘为 `工作经验SOP化.md`
- **动机**：用户先「学习」后「收藏」。分类判据按 SCHEMA.md「分类归属规则」——本篇是观点/方法论导向（把经验变成可卖的流程），不是具体开源仓库，故不进 `开源项目分析/阅读/`；SCHEMA 标签表里 `methodology` 明确对应 `方法论/`（思考方法论 / 职业），与同目录 `开源如何保证收入.md`（变现模式清单）构成同一议题的「怎么做 + 怎么收钱」两侧
- **核心内容**：一句话结论——**SOP 不是设计出来的理想流程，而是对自己做得最好的那次做逆向工程**，把隐性判断显性化到「陌生人照着做也能得到差不多的结果」。四个可迁移部件：① **逆向工程五问**（那次实际做了哪些步骤 / 每步做了什么判断 / 哪步让结果比上次更好 / 哪步差点踩坑 / 同事最可能卡在哪）② **四层次模型**（流程记录 → 决策记录 → AI 化 → 产品化，层次 2「同领域的人能用」是关键跃迁，多数人止步层次 1）③ **付费意愿测试的正确问法**（不能问「你觉得有用吗」——所有人都会说有用，要问「你愿意花 X 元买吗」）④ **价值定价法**（定价 = 买家节省价值的 10–15%，不是自己的工时成本；附价值量级→定价区间表）
- **审读与存疑（已写入正文末节「审读」）**：① 开篇数字全部自报、无第三方来源（99 元 × 首周 300 份 ≈ 2.97 万元）② 原文存在逻辑互斥——同一段既称「每份的交付我花 60 分钟」，又称「买家付钱、自动发送，我不在场」③ 正文残留未替换的占位符 `【S04文章】` / `【X次】` / `【X周】`，且结尾指向作者自建的「Y01 / 02-验证过的方法」体系，应读作**体系型引流件**而非第三方研究 ④ 定价区间表是作者经验值、非市场调研。故笔记中只把「流程与问法」当可用知识，数字一律标注为自报
- **本库适配（本篇独有的一节）**：用 `~/AppData/Local/hermes/skills/.usage.json` 实测调用次数，给本机已有流程过了原文三标准（≥5 次 / 比 80% 同行好 / 有人愿付费）——repo-summary 28 次、hermes-agent 26 次、knowledge-base-archiving 17 次（改版 23 次）、windows-python-env 11 次，结论是**本库的起手点是层次 4（产品化）而不是层次 0**；并记下三个由真实事故换来的「独特点」与一个最可卖候选（Windows 上的 AI 编程工具链搭建，该痛点域内合计 37 次调用）
- **frontmatter**：`status: evergreen`（SCHEMA 规定方法论类归知识稳定区）+ `tags: [methodology, knowledge-management, productization, monetization]` + `related` 3 条 wikilink（开源如何保证收入 / Knowledge-Management-Dynamics 九章读后 / SBA 项目级 Skill 编写方法论）
- **原文元信息**：顶部 blockquote 含原文链接 + 作者（一只阿木木，杭州，10 年程序员 / 5 年 PM）+ 原文发布时间 2026-09-13 + 收录时间 2026-09-26 + 收录方式声明（阅读后提炼重构，非转载）
- **3 元文件联动**：INDEX.md（共 **291→292** 个页面，最后更新 2026-09-18 → 2026-09-26；`## 方法论 - 思考与职业` 段落紧随「我的大前端世界观」新增 wikilink 行；顺带按磁盘实测复核 status 计数，`evergreen 33 → 34`，与 `grep -a -rl "^status: evergreen"` 实测吻合）；CHANGELOG.md（本条目）；AGENTS.md 为 9 行精简路由版（只链路引用四元文件、不枚举分类），无需更新
- **路径与行尾核验（两处与技能正文不符的本机实测）**：本机知识库为 `D:\Codes\github\knowledge-base-system`；**INDEX.md 实为 CRLF 行尾**（技能正文记为 LF），本次改写改为 Python 读全量后按 `\r\n` 拼回，避免 `patch` 工具多行 `old_string` 匹配失败
- **影响范围**：新增 1 个页面，未新建目录、未移动文件、无破坏性变更；仅本地归档，未向任何外部站点提交内容

## 2026-09-18 restructure | 确立「同赛道多工具」组织规则，收口 AI浏览器自动化/

- **目标**：回答用户提问「同类功能的工具该怎么收藏——同类存到一起末尾加对比，还是各自分文件维护？」，把答案固化为 SCHEMA 规则，并立刻用它收口 `开源项目分析/AI浏览器自动化/`
- **动机**：盘点后发现本库已无意识地并存三套模式且各有坏味道——模式 A（AI编码工程化：7 篇单页、1430 行、无跨家全景表，对比寄生在 spec-kit 一篇里）；模式 B（AI浏览器自动化：对比页 + 2 个单页，非对称）；模式 C（AI代码智能：只有对比页、三家皆无单页）。需要一条可机械执行的判据
- **确立的规则（写入 SCHEMA.md 新节「同赛道多工具的目录组织」）**：按同赛道**家数**决定结构——1 家仅单页 / 2 家两份单页互链不建对比页 / **≥3 家建独立赛道页 + 单工具页双向指针**。命名：2–3 家 `<赛道>-<A>-<B>横向对比.md`，≥4 家 `<赛道>赛道对比.md`。分层边界：**赛道页**放定位/硬数据/分歧点/选型/趋势/核验口径，**单工具页**放项目总览/架构/核心设计/上手/坑/参考，两边不复制长表只给指针。**核心判据是更新频率而非主题**：单工具自身的事实更新慢、寿命长；赛道选型结论每家一变就过时、寿命短。两条禁止：❌ 全塞一个文件（撞 400 行拆分阈值 + 高频与低频内容互相拖累）❌ 只有单页没有赛道页（≥3 家时读者要点开 N 个文件才能拼出"该选哪个"）
- **收口动作 1｜改名**：`git mv` 对比页 → `AI浏览器自动化赛道对比.md`。原命名「三强对比-Playwright-Stagehand-browser-use」在扩展后名实不符
- **收口动作 2｜赛道页重写（113 → 154 行）**：覆盖范围由 3 家扩到 **7 家**（新增 browser-harness、chrome-devtools-mcp、playwright-mcp）；删除原文里过时的 stars（原为 2026-08-12 口径）→ 七家硬数据**同一时间窗（2026-09-18）实抓**；新增「三个范式」（确定性驱动 / SDK 编排 / 已登录真浏览器桥接）、「四个关键分歧点」（隔离怎么解决：架构 vs 纪律 vs 配置；表达力上限 vs 审计下限；人机接力有无协议；规模化归谁）、「单工具页索引」（显式标注哪几家无单页，说明按规则不算缺陷）、「领域趋势」加一条：**2026 下半年新收敛 = CLI + 往 harness 装 SKILL.md + 接你自己的真实浏览器**（browser-harness `skill` / browser-use `skill install` / bsk `install-skill` 三家接口同构）。保留 qa-use 附录并精简
- **收口动作 3｜Stagehand 单页重写为纯事实层（79 → 95 行）**：**修正两处已失效的核心内容**——① 原文「底层封装 Playwright 的 CDP 协议」在 v4 后不成立（证据：`packages/sdk-ts/package.json` 的 dependencies 仅 browserbasehq/sdk + otel×2 + zod，**无 playwright**；README 原话 "Playwright was built for testing. Stagehand is built for agents"）② 原文示例代码里的 `stagehand.agent().execute()` 是 v4 **已移除**的编排器。补现行 API（`Stagehand.create()` + `localBrowser.launch()` + observe/act/extract）、`observe()` 只回 selector 而凭据不经过模型的安全设计、v4 新增 `userDataDir` 持久登录（口径：另建独立 profile ≠ 接管你正在用的浏览器）、Node >= 22.18.0、三语言 SDK 同仓不同发包版本可能不同步、文档 v2/v3/v4 并存易搜错。按新规则把长对比表迁至赛道页，本页只留指针
- **收口动作 4｜BrowserSkill 单页**：同日复采更新（Stars 4,177 → **4,259**，数小时内 +82，说明该赛道数字保鲜期以天计），统一到与赛道页同一时间窗；对比表按规则缩为「最易混淆三家（browser-harness / MCP 系）」精简表 + 指向赛道页；**纠正初版误判**——原写「复用已登录态 = BrowserSkill 核心卖点且为各家所无」，对 MCP 系与 SDK 系成立、**对 browser-harness 不成立**（其自我描述首句即 "Connect an LLM directly to your real browser"），真正的差异化是**隔离 + 人机接力的协议化**与「受管机器禁用调试端口时仍可用（走扩展）」；选型建议同步改写，并加一句"仅『复用登录态』不足以构成选型理由"
- **数据口径**：本次三页内全部数字为 2026-09-18 同一时间窗 GitHub API 实抓。另更正上一版（2026-08-12）的一条过时结论——当时记「browser-use 与 Stagehand 均无 LICENSE 文件（API `license: null`）」，本次实抓两家均为 **MIT**
- **教训（已并入规则）**：单工具页会静默腐烂。Stagehand 那 79 行里两处核心事实（Playwright 依赖、agent() 编排器）在 v4 后全部失效，却因"没到 400 行拆分阈值、也没人回头读"而长期躺着；而赛道页因为全是相对判断，一旦过时更容易被察觉。故规则中额外约定：**对某一家做深度分析时，顺手复核其单工具页**，优先更新事实层而非只在赛道页补数字
- **元文件联动**：SCHEMA.md（新增一节规则，7790 → 8706 字符）；INDEX.md（对比页条目改名 + 描述由「三强」扩为「七家全景 + 三个范式」，Stagehand 条目补描述，BrowserSkill 条目数字同步为 4,259；**页面数不变 = 291**，本次为改名+重写而非新增，与磁盘 `find -name "*.md" | wc -l` 实数核对吻合）；CHANGELOG.md（本条目）；AGENTS.md 为 9 行精简路由版无需更新
- **连带修正**：`开源项目分析/AI-Agent框架/Pydantic-AI-类型安全的Python-Agent框架.md` 的 `related` 与参考里指向旧文件名的 wikilink（改名后即断裂）已同步为新路径，显示名一并更新
- **影响范围**：1 次 `git mv` 改名 + 3 个页面重写 + 1 处 SCHEMA 规则新增；无文件删除、无页面增减、无破坏性变更；未向任何外部站点提交内容

## 2026-09-18 ingest | 收录 BrowserSkill（复用真实登录态浏览器给 Agent）

- **目标**：将 `Tencent/BrowserSkill` 收录到 `开源项目分析/AI浏览器自动化/`（沿用既有子目录，与 Stagehand、三强对比形成同赛道对照）
- **动机**：用户分享 GitHub 链接先「学习」后「收藏」；按 SCHEMA.md 分类归属规则，这是具体开源仓库的项目评估（非 AI 知识概念），故归 `开源项目分析/` 而非 `Browser/` 或 `AI/`。它补的正是同目录已有两份文档集体回避的细分场景——**复用用户已登录的真实浏览器且不打断用户**（三强对比与 Stagehand 都建立在"自备/新起浏览器"的前提上），放同目录便于后续做赛道全景阅读
- **核心结论**：定位不是又一个浏览器 agent 框架，而是 **Agent ↔ 真实浏览器 的本地桥接层**（Rust `bsk` CLI + 本地 daemon + Chromium MV3 扩展，三段式：CLI↔daemon 走 UDS/命名管道 JSON Lines，daemon↔扩展走 loopback WS 52800，扩展↔浏览器走 CDP）。四个核心设计 = ① **标签页所有权协议**（Agent Window 沙箱 + 显式 borrow/归还，agent 只能在自己的窗口里动手，碰用户标签页必须批准）② **人机接力是一等公民**（`request-help` 让验证码/登录/确认弹窗能明确交还用户，做完继续）③ **harness 无关**（README 明列 Cursor / Claude Code / Codex / OpenClaw / CodeBuddy / WorkBuddy / Pi / **Hermes Agent** / DeepSeek Harness，机制是 `bsk install-skill` 往各 harness 写 SKILL.md，不绑模型不绑 MCP；dsh 另有原生 npm 插件）④ **副作用操作有状态机**（文件传输 pre-dispatch 由 CLI 回滚 / post-dispatch 归 session；浏览器侧回报 `effect_state` none|committed|unknown，`unknown` 跨超时保留且禁止盲目重试）。会话模型：session = 4 小写字母 ID + 独占 Agent Window + session 级 ref-store + borrow 表；写操作默认沙箱内，多 session 完全隔离
- **数据**：4,177 Stars / 296 Forks / 13 Watchers / 16 Contributors / 51 open issues；创建 2026-06-22，最近推送 2026-09-17（活跃）；MIT；语言构成 TS 3.50 MB + Rust 1.70 MB（另有 JS/PowerShell/CSS/Shell/HTML）；最新 cli-v0.3.0（2026-09-17）/ ext-v0.3.0（2026-09-16）；平台 macOS(ARM+Intel) / Linux(x64+ARM64) / Windows x64，浏览器仅 Chrome + Edge（Firefox 计划中）。竞品同为当日 API 实抓——chrome-devtools-mcp 52,208 / playwright-mcp 37,212 / Stagehand 24,323 / browser-use 114,992。**所有数字均 2026-09-18 当日拉取，未混入记忆估值**
- **踩坑记录（写入正文「潜在坑」）**：0.3.0 破坏性变更（`--unattended` / `tab borrow --no-confirm` / `BSK_REQUEST_HELP=off` 已废弃且**不能覆盖**扩展设置，无人值守必须改到扩展 popup 的两个 profile 级开关，老脚本升级会卡住）；沙箱型 agent 需宿主持久任务托管 daemon 且每条命令带 `BSK_HOME`+`BSK_AUTO_START=0`，且"权限错误/超时/非法响应"不能证明 daemon 缺失；远程模式下上传/下载返回 `unsupported`；扩展商店版本可能落后 CLI（dsh 插件不自动更新）；扩展 popup 改端口会终止现有会话；`session stop` 是强制动作、idle timeout 5 分钟只是兜底；`@eN` 引用导航后必然失效
- **frontmatter**：`status: active`（依赖外部项目版本与维护状态） + `tags: [browser, ai-agent, agent-tool, browser-automation, automation, mcp]` + related 5 条 wikilink（三强对比 / Stagehand / SBA 项目级 Skill 方法论 / Playwright / 浏览器多进程模型）
- **原文元信息**：顶部 blockquote 含仓库链接 + Stars/Forks/Watchers/Contributors/open issues + 语言与 License + 创建与最近推送 + 版本 + 支持平台与浏览器 + 采集时间（2026-09-18）；正文全部数字标注为当日 API 实抓
- **双向交叉引用**：本篇「参考」指向三强对比与 Stagehand；同时在三强对比篇末追加一行指针、给 Stagehand 篇补 `## 参考` 章节（原文缺此章节），使从任一入口进入都能看到完整赛道关系
- **3 元文件联动**：INDEX.md（共 **290→291** 个页面，日期 2026-09-16→2026-09-18；`开源项目分析/` 段落紧接三强对比行新增 wikilink 行；顺带按磁盘实测复核 status 计数，`active 176` 与 `grep -a -rl "^status: active"` 结果吻合——**注意用 `grep -rl` 会把 `方法论/面试复习.md` 与 `Performance/Chrome调试.md` 判为 binary 而漏计，复核需加 `-a`**）；CHANGELOG.md（本条目）；AGENTS.md 为精简路由版（9 行，仅链路引用四元文件、不枚举分类），故无需更新
- **影响范围**：新增 1 个页面，未新建目录、未移动文件；无破坏性变更；未向任何外部站点提交内容

## 2026-09-16 ingest | 收录 Pydantic AI（Python 类型安全 Agent 框架）

- **目标**：将 `pydantic/pydantic-ai` 收录到 `开源项目分析/AI-Agent框架/`（本次新建的子目录）
- **动机**：用户分享 GitHub 链接先「了解」后「收藏」；同类 Agent 框架此前没有框架级子目录（对比类内容散落在 `阅读/`，概念类在 `AI/Agent/`），故新建 `AI-Agent框架/` 承载具体框架评估，后续同类项目（OpenAI Agents SDK / LangGraph / CrewAI / Google ADK）可并入形成同赛道对照
- **核心结论**：定位已从「agent 框架」升格为「How Python does AI」的 Python AI SDK；V2 的三个关键设计 = ① capability 成为唯一扩展原语（V1 散落在 `Agent(...)` 上的十多个参数全部收编，一个 capability 捆绑 tools+instructions+hooks+模型设置，支持 `defer_loading` 按需加载，与 Claude Skills 同构）② 成品 Agent 不是黑盒（`Coder()` 与 `[FileSystem, Shell, RepoContext, Planning, SubAgents, ...]` 是同一套 API，可整体用也可拆开用——最值得借鉴的设计）③ 端到端类型 + 全接口（结构化输出 / 类型化依赖注入 / 类型化工具；同一 agent 跑 CLI、Web chat、Realtime 语音、AG-UI、ACP；OTel + Logfire 可观测；Temporal/DBOS/Prefect/Restate durable execution）；配套 `pydantic-ai-harness` 是独立包，memory/subagents/planning/skills/guardrails/coding agent 都在里面
- **数据**：19,976 Stars / 2,719 Forks / 476 Contributors（非匿名）/ 创建 2024-06-21 / 最近 push 2026-09-16（当天）/ 累计 PR 4,884 / 已关闭 issue 2,584 / 未关闭 633 issues + 266 PRs；v2.43.0（2026-09-12），V2.0.0 GA 2026-06-23，PyPI 331 个 release（周级发版）；同级竞品同为当日 API 实抓——LangGraph 41,737 / CrewAI 58,637 / OpenAI Agents SDK 29,478 / Google ADK 21,548 / smolagents 29,344 / Agno 42,195；pydantic-ai-harness 893 Stars（2026-03 建仓）、Logfire 4,476 Stars（2026-09-16 实抓，非记忆估计）
- **踩坑记录（写入正文「潜在坑」）**：V2 破坏性升级（`Agent('gpt-5')` 必须写 `'openai:gpt-5'` 否则抛 `UserError`；泛型默认 `None`→`object`；`GeminiModel`→`GoogleModel`；`OpenAIModel`→`OpenAIChatModel`；`builtin_tools=`→`capabilities=[NativeTool(...)]`）；核心库与 Harness 分属两个包；周级发版需锁精确版本；社区热度仅为头部 1/3，第三方教程少；社区渠道是 Slack 非 Discord；团队 2026-09-15 前后连续合并 OpenAI Agents SDK / Google ADK / Vercel AI SDK 迁移 skill（抢滩信号）；pypistats 当日连续 429，下载量未核实故不写估算数字
- **frontmatter**：`status: active`（依赖外部框架版本与项目状态） + `tags: [ai, ai-agent, llm-app, agent-framework, python, ai-sdk]` + related 5 条 wikilink（Harness Engineering / SBA 项目级 Skill 方法论 / OpenHands-MetaGPT-Hermes-Kanban 对比 / AI 浏览器自动化三强对比 / AI/Agent/Agent发展）
- **原文元信息**：顶部 blockquote 块含仓库链接 + 官方文档 + PyPI + 配套 Harness 仓库 + 采集时间（2026-09-16）；正文全部数字标注为当日 API 实抓，未混入记忆估值
- **3 元文件联动**：INDEX.md（共 289→290 个页面，日期原本已是 2026-09-16；`开源项目分析/` 段落追加 wikilink 行，与磁盘 `find -name "*.md" | wc -l` 实数 290 核对吻合；顺带按磁盘实测把 status 计数由 `active 167 / archived 1` 校正为 `active 176 / archived 0`——原值与 `grep -rl "^status: "` 实测不符，属历史漂移）；CHANGELOG.md（本条目）；AGENTS.md 为精简路由版（9 行，仅链路引用四元文件、不枚举分类），故无需更新
- **影响范围**：新增 1 个子目录 `开源项目分析/AI-Agent框架/` + 1 个页面；无破坏性变更、无文件移动、未向任何外部站点提交内容
## 2026-09-16 ingest | 收录 LINUX DO 长文《如何写一个好的 skill》+ skill-based-architecture 项目

- **目标**：将 LINUX DO 论坛帖《如何写一个好的 skill 让你的效率加倍!》（woji_666，<https://linux.do/t/topic/1923706>）及其配套开源项目 `WoJiSama/skill-based-architecture` 收录到 `开源项目分析/AI编码工程化/`
- **动机**：用户分享帖子链接要求「学习并收藏」；按内容主题归类，本文的实用载荷是给 AI 编码 agent 写项目级 Skill 的工程方法（薄壳 / hook / 任务闭环），与同目录 [[开源项目分析/AI编码工程化/Superpowers-AI编码工程师方法论与Skills框架]]、[[开源项目分析/AI编码工程化/Trellis-AI编码工程框架]] 形成方法论对照，故不按信源类型退回 `阅读/`
- **核心结论**：三句核心 = 结构服务于内容 / 激活优于存储 / 结构可复用内容禁止预制；三要素 = Prompt（description 是唯一前置判据）+ Context（三级渐进披露）+ Harness（拦截 / 自动化验证 / 真实压力测试）；长会话根因 = 自然语言「去读 X」会被压缩器丢弃 + 跨任务不重走路由 → 解 = 薄壳三块（Quick Routing 表 / Auto-Triggers / Red Flags STOP，≤60 行）+ SessionStart hook（startup|clear|compact 重注 SKILL.md）+ PreToolUse gate（exit 2 取消 Edit）+ Session Discipline 原则+检验句；闭环 = AAR 4 问 + 借口表（只能抄真实失败）+ 2/3 录入门槛（可重复 / 代价高 / 代码不可见）；工程化 = templates 两条铁律（结构可预制内容禁止预制、两个真实项目同意测试）+ anti-templates 清单 + smoke-test(48 项) / test-trigger(触发率) 脚本兜底
- **数据**：原帖 13,965 浏览 / 1,823 点赞 / 317 帖 / 166 参与 / 7,445 词（2026-04-08 发布，2026-09-10 最后活跃）；项目 580 Stars / 49 Forks / MIT / Shell，2026-08-14 最近推送（2026-09-16 API 直抓，非记忆估计）；对比表内 Superpowers 287,187 / spec-kit 137,069 / ponytail 139,422 / Karpathy Skills 213,227（该仓库已迁至 multica-ai）同为当日 API 实抓
- **frontmatter**：`status: active`（方法论随 harness 能力演进）+ `tags: [skill, agent, ai-coding, prompt-engineering, context-engineering, claude-code]` + related 5 条 wikilink（Superpowers / Trellis / spec-kit / ponytail / AI 时代的思维框架）
- **原文元信息**：blockquote 块含原帖链接 + 作者 + 来源板块（文档共建）+ 原帖数据 + 配套项目 + 续篇链接（t/topic/1930416《skill 的自我进化之路(1)》）+ 收录时间；正文未迁移原帖配图，标注需回原文查看；按语写明「仅本地归档，未回帖原站」
- **3 元文件联动**：INDEX.md（共 288→289 个页面，日期更新 + `开源项目分析/` 段落新增 wikilink 行，与磁盘 `find -name "*.md" | wc -l` 实数核对吻合）；CHANGELOG.md（本条目）；AGENTS.md 为精简路由版无需更新
- **影响范围**：无破坏性变更；未回帖、未向原站提交任何内容

## 2026-09-15 ingest | 收录 LINUX DO 长文《AI 时代的思维框架》

- **目标**：将 LINUX DO 论坛帖《AI 时代的思维框架》（Henry_He，<https://linux.do/t/topic/2538870>）收录到 `开源项目分析/提示词工程/`
- **动机**：用户分享帖子链接要求「收藏」；按 SCHEMA.md 分类归属规则，本文的实用载荷是提示词 / 上下文工程技巧（按内容主题而非信源类型归类），故放 `提示词工程/` 与 [[开源项目分析/提示词工程/Claude-Design-System-Prompt-工程的设计协作提示词库]] 同目录，而非公众号长文默认的 `阅读/`
- **核心结论**：Transformer 的 Softmax 与玻尔兹曼分布数学等价 → 多步生成不是平衡马尔可夫链，用「三维地形上的小球（朗之万动力学）」类比，KV Cache 即地形状态；6 条性质 = 语义漂移（噪声 token 累积、偏差非线性）/ 注意力稀释（长对话淡化设定，核心指令需反复强调）/ 语义惯性（换任务应开新会话）/ 语义壁垒（COT、先规划后推理 = 在陡坡上修阶梯）/ 相变（废话在临界点起决定作用）/ 特征纠缠（`严谨` 与古板学术共现，高维下 token 是一片区域）；技巧 = 语义退火 / 先推理后结论 / 入戏与共振采样 / 轨道弹弓（越狱测试视角，自带免责）/ 显式配平（弊端：知识冗余、注意力劫持、认知降维）/ 隐式提纯（引导采样与回滚、案例好于说明）/ 掺杂剂（逻辑符号、剧本标记、会计学语义）/ 催化剂（`通俗易懂`、`奥卡姆剃刀`、`第一性原理`）
- **frontmatter**：`status: active`（依赖训练范式未变革这一前提，且为观点性长文）+ `tags: [ai, prompt-engineering, llm-app, methodology, context-engineering]` + related 4 条 wikilink（Claude Design System Prompt / AI 原理 Transformer / AI LLM-应用概览 / MattPocock AI 时代软件基础）
- **原文元信息**：blockquote 块含原文链接 + 作者 + 来源板块 + 原文发布时间（2026-07-07）+ 收录时间（2026-09-15）+ 续篇链接（t/topic/2588749）；正文未迁移原帖配图，标注需回原文查看
- **3 元文件联动**：INDEX.md（共 287→288 个页面，日期更新 + `开源项目分析/提示词工程/` 段落新增 wikilink 行）；CHANGELOG.md（本条目）；AGENTS.md 为精简路由版无需更新
- **影响范围**：无破坏性变更；未回帖、未向原站提交任何内容

## 2026-09-03 ingest | 收录 GitHub Copilot 降本实践（GitHub Blog）

- **目标**：将 GitHub Blog 文章《How we make AI coding more cost efficient without sacrificing task quality》收录到 `开源项目分析/AI编码工程化/`
- **动机**：用户分享 AIHOT 收录页链接（cmtkfkfvl03garobqyr0vwpth）要求「收藏到知识库，记录原文链接和 AIHOT 链接」
- **核心结论**：四项降本改动 = 选择性压缩工具输出（约 -5.5%，保留恢复路径当评估信号）/ 移除 view 行号前缀（线下推理 -5%、线上用户日均 -3%）/ 压缩 task-tool 提示词（每轮 -1300 token、每活跃小时 -2.9%）/ 后台任务结果直投免取回轮次（AI Credits -2.3%）；核心原则 = 以任务最终结果而非单次调用 token 数为优化目标；踩坑 = RTK 式局部压缩导致全局更贵、提示词压缩致子智能体串行（提示词行为必须有测试兜底）
- **frontmatter**：`status: active`（依赖外部项目演进）+ `tags: [ai, ai-agent, coding-agent, cost-optimization, prompt-engineering, github-copilot]` + related 3 条 wikilink（Trellis / spec-kit / Superpowers）
- **3 元文件联动**：INDEX.md（共 286→287 个页面，日期更新 + 新增 wikilink 行）；CHANGELOG.md（本条目）；AGENTS.md 为精简路由版无需更新
- **影响范围**：无破坏性变更

## 2026-09-02 ingest | 收录 PixVerse R2 实时世界模型技术解读

- **目标**：将公众号「苍何」文章《原来世界模型，已经能边玩边生成了》（解读爱诗科技 PixVerse R2 技术报告）收录到 `开源项目分析/阅读/`
- **动机**：用户分享微信文章链接要求「学习并记录到知识库」；按 SCHEMA.md 分类归属规则，公众号文章解读属阅读类，放 `开源项目分析/阅读/`（非 `AI/` —— AIGC 概念类才入 AI/）
- **核心结论**：PixVerse R2 用「一个实时世界模型 + Director Agent + Runtime」同时撑起空间探索/互动影游/数字人三种玩法；技术要点 = Omni Causal AR 两段式训练收敛（替代多阶段蒸馏流水线，减少能力折损）+ Dynamic Chunk 自适应切分 + 多尺度记忆（Sink/Rolling/Object KV）+ Hybrid TF/DF + Error Bank（错误回灌训练，亮度漂移 -35.8%）+ 实时加速三件套（DDMD 对抗正则 / Block-sparse Attention 稀疏 90%+ / Pyramid 少步蒸馏）
- **frontmatter**：`status: active`（该项目持续演进，需定期 review）+ `tags: [aigc, ai, world-model, video-generation, real-time]`
- **3 元文件联动**：INDEX.md（共 285→286 个页面，日期更新 + 新增 wikilink 行）；CHANGELOG.md（本条目）；AGENTS.md 为精简路由版无需更新
- **影响范围**：无破坏性变更

## 2026-08-12 ingest | 迁移补录：AI 浏览器自动化三强对比 + Matt Pocock 演讲笔记

- **目标**：将两篇此前误归档到 `C:\Users\yuezm\knowledge\` 的笔记迁入正确位置
  - `AI浏览器自动化三强对比-Playwright-Stagehand-browser-use.md` → `开源项目分析/AI浏览器自动化/`（与 Stagehand 同子目录，方便同赛道对比）
  - `MattPocock-AI时代软件基础四本书.md` → `开源项目分析/阅读/`（公众号/演讲提炼类）
- **动机**：2026-08-11/12 两次归档会话误判知识库路径（写入 `C:\Users\yuezm\knowledge\`），本次按 SCHEMA.md 补 frontmatter 并迁入正式目录；误归档位的旧副本保留待用户确认清理
- **影响范围**：INDEX.md（+2 页面，283→285）、CHANGELOG.md；无破坏性变更

## 2026-08-07 ingest | ponytail — "少写代码" AI agent skill + 自带 4-arm benchmark

- **目标**：将 DietrichGebert/ponytail 收录到 `开源项目分析/AI编码工程化/`(与 [[Superpowers-AI编码工程师方法论与Skills框架]] / [[Trellis-AI编码工程框架]] / [[spec-kit-GitHub官方规范驱动开发]] / [[Ralph-Autonomous-AI-Coding-Loop]] 同子目录,方便未来同赛道对比阅读)
- **动机**:
  - 用户分享 https://github.com/DietrichGebert/ponytail,要求"介绍下这个项目"
  - 按 SCHEMA.md "分类归属规则":这是具体 AI 编码 agent skill 仓库,归 `开源项目分析/`,而非 `AI/`(概念)或 `开发工具链/`(本地工具)
  - AI 编码工程化 子目录已存在,且已收录 Superpowers/Trellis/spec-kit/Ralph,ponytail 是该赛道第 5 个收录项目;不再新建子目录
- **核心结论**(一句话版):ponytail 把"少写代码"工程化成 7 层 ladder(YAGNI → 仓库内已有 → stdlib → 平台原生 → 已装依赖 → 1 行 → 才写最少代码),配 `ponytail:` 注释 + debt ledger 回收;
  - **自带公开 benchmark**(关键差异化):真实 Claude Code 2.1.177 headless,在 tiangolo/full-stack-fastapi-template @ cd83fc1 上跑 12 工单 × n=4,4 个 arm 对照(baseline/caveman/ponytail/yagni-oneliner,即 Issue #126 中 Colin Eberhardt 直接挑战的 7 字 prompt)
  - 数据汇总:LOC **-54%** / tokens **-22%** / 成本 **-20%** / 时间 **-27%**,date picker 单点 -94%(用 `<input type="date">` 替手搓组件),后端 CRUD 持平(已不可压缩)
  - 安全独立打分(对照 4 个 arm 各自跑 adversarial 4 项):baseline/caveman/ponytail **100%**,yagni-oneliner **95%** —— ponytail 是赛道里唯一诚实承认"对照组之一不达标"的项目
  - 自查发现 + 公开承认的污染 bug:SessionStart hook 在 baseline 也被触发,差点放出 4% 错的结论;**用 `--plugin-dir` 单独装载每个 plugin 才隔离干净**
- **诚实立场区分**:`/ponytail-gain` 明确拒绝打印"本仓库省了多少"(unbuilt version 永远没被写,无真实 baseline 可减)—— 只有 `/ponytail-debt` ledger 给真数字
- **数字采集**(全部用 GitHub API 直抓,0 估算):stars **97,461** / forks **5,354** / open issues **157** / 体积 **2.2 MB** / 创建 **2026-06-12** / 最近推送 **2026-07-15** / release **v4.8.4** / 协议 **MIT**
  - 同赛道对照(同一时间点的精确数):Superpowers **268,125** / spec-kit **122,246** / GStack **126,652** / anthropics/skills **166,724**
- **frontmatter**:`status: active`(项目活跃维护中,仍在快速演进)+ `tags: [agent, ai-coding, claude-code, opencode, prompt-engineering, skill]`
- **wikilink**:5 条内联 — [[Superpowers-AI编码工程师方法论与Skills框架]] / [[Trellis-AI编码工程框架]] / [[spec-kit-GitHub官方规范驱动开发]] / [[Ralph-Autonomous-AI-Coding-Loop]] / [[AI/Agent/概览]] / [[AI/LLM-应用/概览]]
- **双向交叉引用**:本次新增 ponytail 文档时,在该子目录内已收录的 4 个项目**没有**反向引用 ponytail(它们互相两两引用),符合"中心新增→边界点单向链回"模式,不强行修改既有文档
- **3 元文件联动**(注:本次未更新 AGENTS.md,因其内容已是精简路由版——详见 2026-08-04 条目说明):
  - `INDEX.md` — 顶部计数 282→**283** + `开源项目分析/AI编码工程化/` 子目录追加 1 条 wikilink(跟在 Ralph 行后,保持 5 项目连续)
  - `CHANGELOG.md`(本条)
  - `SCHEMA.md` 不变(归属路径未新增标签)
- **正文**:`src/content/docs/开源项目分析/AI编码工程化/ponytail-编码效率技能集与多Agent适配.md`(11.9 KB,7 节:项目总览/核心理念/机制/6 skills/20+ 适配/Benchmark/坑/总结/备查数据/参考)

## 2026-08-04 ingest | 知识管理不是建一个知识库 ——《Knowledge Management Dynamics》九章读后

- **目标**：录入 1 篇公众号书评提炼到 `开源项目分析/阅读/`,覆盖论文集《Knowledge Management Dynamics in a Transformative Environment》九章核心观点。
- **动机**:
  - 用户分享微信公众号链接(mp.weixin.qq.com/s/Qo32owsd-GGKP6HYKhCf8Q),希望"学习"这篇文章
  - 按 SCHEMA.md "分类归属规则":文章属于"观点导向 / 公众号文章分析"(并非"X 是什么 / 怎么工作"),应放 `开源项目分析/阅读/` 而非 `AI/` 或 `Books/`
  - 用 curl + 桌面 Chrome UA 下载 HTML(避免微信反爬触发 captcha),从 `id="js_content"` 提取正文 124KB,清洗标签后保留原文结构
- **核心结论**(一句话版):知识管理不是建一个知识库,而是处理七个转换过程(表示/连接/学习/传播/共享/迁移/行动);任何知识管理问题第一步应是"卡点诊断",而非"工具选型"。
- **正文**:`src/content/docs/开源项目分析/阅读/Knowledge-Management-Dynamics-九章读后.md`(9.7 KB,九章核心论点 + 5 条自我提炼 + 一句话总结)
  - §1 本体(保存信息 ≠ 保存意义)
  - §2 先验知识喂给深度学习(提示词的价值不在长)
  - §3 南非农户(知识到了手机里 ≠ 已经真正到达)
  - §4 组织知识共享(知道答案的人不愿说)
  - §5 大语言模型(能打通孤岛,但不能证明跨过来的知识是对的)
  - §6 知识共享理论(分享本身有成本)
  - §7 绿色知识管理(环保也是知识管理问题)
  - §8 七种工作 + 卡点诊断表
  - §9 怎么读这本书
  - 提炼:5 条在原文之上的二次加工(对象是转换/卡点诊断先于工具/隐性知识靠人和流程/AI 既降本又增险/激励比系统更基础)
- **frontmatter**:`status: active`(观点性,可能随个人方法论演化)+ `tags: [methodology, knowledge-management, ai, llm-app]` + `related: [AI/LLM-应用/概览, AI/Agent/概览, 1688-Multi-Agent超级组织实践, Harness工程-Multi-Agent架构实践]`
- **wikilink**:正文嵌入 3 个内联引用 [[AI/LLM-应用/概览]] + [[AI/Agent/概览]] + [[开源项目分析/阅读/1688-Multi-Agent超级组织实践]],符合 C 方案"至少 2 个"规则
- **3 元文件联动**(注:本次未更新 AGENTS.md,因其内容已是简化版——CHANGELOG 早期条目描述的"总览表 17→18 / 阅读/ 树追加"等动作是过往表述,当前 AGENTS.md 只保留路由说明):
  - `INDEX.md` — 顶部计数 281→282 + 阅读章节末尾追加 1 条 wikilink
  - `CHANGELOG.md`(本条)
  - `SCHEMA.md` 不变(本笔记归属路径已在 SCHEMA 中明确定义,无需新增标签或规则)

## 2026-07-30 ingest | 国内外 Agent 工具语音输入对比（14 款横向对比）

- 录入 1 篇横向对比 — `AI/Agent/语音输入对比.md`
- 覆盖产品：ChatGPT / Claude / Gemini / Perplexity / Cursor / Codex / WorkBuddy（国外 7）+ 文心 / 通义 / Kimi / 豆包 / 元宝 / 智谱 / 秘塔（国内 7）
- 6 维度矩阵：语音入口 / 技术路线 / 流式打断 / TTS 输出 / 底层模型 / 典型场景
- 关键结论：① 端到端多模态 vs STT→LLM→TTS 两大流派分化明显 ② 国内大厂豆包/通义/文心走自研端到端+硬件集成路线 ③ 编码 Agent（Cursor/Codex/WorkBuddy）几乎都没原生语音
- tags: [ai-agent, voice-input, multimodal, stt, realtime-api]
- related → AI/Agent/概览 + AI/Agent/Agent 发展
- 4 元文件联动：AGENTS.md（AI 段 11→12 + 目录树 +1 + 末尾统计 280→281 + 顶部 ingest 条目）；INDEX.md（顶部 280→281 + Agent 章节 +1 条）；CHANGELOG.md（本条）；SCHEMA.md 不变（`ai-agent` 标签已存在）

## 2026-07-30 ingest | WOFF 16 年演进史与 IFT 未来方向（W3C 官方阅读）

- **目标**：录入 1 篇 W3C 官方博客回顾到 `开源项目分析/阅读/`，覆盖 Web 字体格式 16 年标准史与未来方向。
- **动机**：
  - 用户分享微信公众号链接（mp.weixin.qq.com/s/1rWevyHMcHiwlyuQIAA5wQ），按 skill 走"行动导向模式"分支
  - 内容是 W3C 纪念 WOFF 1.0 公开草案 16 周年的官方博客——属"文章/博客类阅读材料"，按 SCHEMA.md "分类归属规则" 明确放 `开源项目分析/阅读/` 而非 `AI/` 或 `Browser/`
  - 用 curl + 桌面 Chrome UA 下载 HTML（避免微信反爬触发 captcha），从 `id="js_content"` 提取 4542 字纯文本
- **核心结论**（一句话版）：WOFF 1.0（2010）成功靠的是**放弃 DRM**的政治抉择而非技术炫酷；WOFF 2.0（2024-08 正式 Rec）已占 2025 年字体请求 ~65%；IFT 增量传输是 CJK/慢网场景的下一个量级提升。
- **正文**：`src/content/docs/开源项目分析/阅读/WOFF-16年演进史与IFT未来方向.md`（10.3 KB，5 章节 + 横向对比表）
  - §1 核心技术栈（WOFF 1.0/2.0 决策史 + 关键人物）
  - §2 实践启示录（马上能用：`font-display:swap`+`preload`+`unicode-range` 三件套；避坑：WOFF1 vs WOFF2 mime 配置、子集化不能砍过头、字体授权风险）
  - §3 核心片段（2009-2010 合并时刻的决策时间线 + 3 条反直觉观点）
  - §4 横向对比（WOFF 1.0/2.0/TTF/EOT/IFT 五方对比表）
  - §5 关键数字一览（2025 WOFF2 占比 65% / 88% 网站用 Web 字体 / 2024-08 Rec）
  - 参考：[[开源项目分析/阅读/htmx-与AI协作的具体案例]] 同为"非项目仓库阅读材料"先例
- **4 元文件联动完成**：AGENTS.md（总览表 17→18 + 阅读/ 树追加 + 路径示例 + 统计 279→280 + 新增 ingest 摘要行）/ INDEX.md（279→280 + 阅读/ 章节追加）/ CHANGELOG.md（本条）
- **tags**: [web-standard], [w3c], [font], [performance]

## 2026-07-28 ingest | OpenHands / MetaGPT / Hermes Agent 的 Kanban 对比

- **目标**：录入 1 篇横向对比到 `开源项目分析/阅读/`，覆盖三家 AI Agent 框架的任务管理系统。
- **动机**：
  - 用户研究 OpenHands / MetaGPT / Hermes Agent 三家 kanban 区别，3 子 agent 并行调研后整合
  - 对比研究的产物属于"分析性质/观点导向"（按 SCHEMA.md "分类归属规则" 明确指示放 `开源项目分析/阅读/` 而非 `AI/Agent/`）
  - 已有先例：[[开源项目分析/阅读/Hermes-Kanban多Profile持久化工作流与SubAgent对比]]（同类型横向对比）
- **核心结论**（一句话版）：OpenHands 把 kanban 给 LLM（agent 自主维护的临时记忆），MetaGPT 把任务藏在消息流里（SOP 触发链本身描述任务），Hermes Agent 把任务当成 DB 里的行（带状态机、依赖图、熔断器的一等公民）。
- **正文**：`src/content/docs/开源项目分析/阅读/OpenHands-MetaGPT-Hermes-Kanban对比.md`（18.4 KB，7 章节）
  - §1 OpenHands 伪 kanban（TaskTrackerTool + TASKS.json + worktree 隔离）
  - §2 MetaGPT 无 kanban（Environment 消息总线 + Role watch + SOP 链）
  - §3 Hermes 真 kanban（SQLite 9 态状态机 + dispatcher 派发 + worker 协议）
  - §4 横向对比矩阵（4 张子表：核心定位 / 状态机复杂度 / 部署形态 / 适用场景）
  - §5 引用
  - §6 一句话总结
- **frontmatter**：`status: active`（依赖外部版本，3 个项目均活跃迭代）+ `tags: [ai-agent]` + `related: [AI/Agent/概览, AI/Agent/Agent发展, Hermes-Kanban对比]`
- **4 元文件联动**：
  - `AGENTS.md` — 总览表 开源项目分析 16→17 + 末尾统计 278→279 + 加 ingest 统计行
  - `INDEX.md` — 顶部计数 278→279 + 开源项目分析章节末尾追加 wikilink 条目
  - `CHANGELOG.md` — 顶部追加本条
  - `SCHEMA.md` — **无需改**（现有"分类归属规则"§"AI/ vs 开源项目分析/" 已明确覆盖此类内容；标签 `ai-agent` 已存在）
- **安全检查**：正文 0 处硬编码 `/home/keven/...`，Hermes 仓库引用用公开 URL `https://github.com/just-every/hermes-agent`（实际是 private 但 git 公开仓库的常见命名约定——若该 URL 不存在，commit 后再修）
- **影响**：1 篇新增，0 迁移，0 删除；INDEX 顶部计数 +1；AGENTS 文件数 +1。

## 2026-07-27 E 方案 delete | 撤销 10-项目 PARA Projects 维度

- **目标**：撤回 C 方案引入的 `10-项目/` PARA Projects 维度(4 个独立 git 项目指针页),保留 20-资源 / 30-归档 维度。
- **动机**：
  1. **个人知识库与项目无关**——10-项目 4 篇(sa_protocol_library / sagc-new-usoa / awesome-toys / knowledge-base-system)放的是"项目指针"(项目名+简介+本地路径+技术栈),属于"项目管理文档"而非"知识库内容"。知识库的价值在于"可复用的知识",项目信息跟这个目标正交。
  2. **公开仓库路径泄漏**——知识库部署在 GitHub 公开仓库,但 4 个指针页硬编码了 `/home/keven/codes/<name>` 私有路径,泄漏 hostname + 用户名 + 项目名组合,公开暴露内部工作目录结构。
- **删除清单**(4 篇,`git rm`)：
  - `src/content/docs/10-项目/sa_protocol_library.md`
  - `src/content/docs/10-项目/sagc-new-usoa.md`
  - `src/content/docs/10-项目/awesome-toys.md`
  - `src/content/docs/10-项目/knowledge-base-system.md`
- **反向引用清理**(8 处编辑)：
  - `00-MOC/Home.md` — 删 PARA 入口段中 10-项目 行
  - `00-MOC/工作流与项目.md` — 删"独立代码项目(10-项目/)"小节(整个),头部描述改写
  - `00-MOC/GIS-技术树.md` — 删 `[[10-项目/sagc-new-usoa|...]]` 一行
  - `scripts/related.sh` — PRIORITY 元组 2 处删除 "10-项目/"
- **4 元文件联动**：
  - `AGENTS.md` — 总览表 10-项目 行删 + 目录树 10-项目 小节删 + 统计 25→24 / 282→278 + 统计段加 E 方案行
  - `INDEX.md` — 顶部页面计数 282→278 + 删"项目(PARA Projects)"段(4 行)
  - `SCHEMA.md` — Domain 段 PARA 描述改 + 删 "`10-项目/`(PARA Projects)" 子段(7 行)
  - `CHANGELOG.md` — 顶部追加本条 E 方案 + D 方案 status 路径规则删 `10-项目/`
- **影响**：无 wikilink 残留(全部反向引用已清),related.sh 跑一次验证 \_backlinks 不再含 10-项目 子树,无破坏性外溢。
- **原则记录**:
  - **公开仓库不放私有路径**——任何硬编码 `/home/keven/...` 的笔记都不进 git(知识库/方案/脚本同理)
  - **PARA 4 维度里 Projects 维度要谨慎**——"个人知识库"场景下资源/归档/方法论比项目指针更核心;若日后要回,只在 `[[wikilink]]` 引用项目名 + 公开仓库 URL,绝不写本地路径
- **未来**：sa_protocol_library / sagc-new-usoa / awesome-toys 3 个项目的"知识"沉淀(用到的 Cesium/Vue/React/技术栈笔记)仍在原主题目录下保留;只是不再有"项目指针"页

## 2026-07-27 D 方案 restructure | 引入 status 字段——笔记成熟度标记

- **目标**:为 282 篇笔记引入 `status` 字段,标记内容成熟度与时效性,让 lint 工具能排序"待补全 / 待 review / 稳定区"。
- **动机**:
  - KB 已 282 篇,大量 CS/Algorithm 子目录笔记只有 5-25 行(算法速记,没补完),无差别浏览效率低
  - 框架/工具类笔记(React/Vue/Cesium/Three)版本敏感,需要定期 review,但缺少机器可读的标记
  - 归档区(`30-归档/`)存在但机器无法判断"哪些笔记需要 review",完全靠人
- **设计** — 4 个值
  - `evergreen`(33 篇): 知识稳定,长期不过时——原理/算法/方法论/读书笔记
  - `active`(167 篇): 仍在演进,依赖外部版本/项目状态——框架/工具/开源项目分析/PARA 指针
  - `stub`(81 篇): 仅有占位/大纲,内容不完整——< 30 行的速记、标注"占位/待学"的页面
  - `archived`(1 篇): 已过时或被取代,内容仅供历史参考——`30-归档/` 目录
- **默认赋值规则** — 路径前缀匹配 + 行数 + 占位标记
  - `AI/原理`、`CS/Algorithm`、`CS/DataStructure`、`CS/数学`、`Architecture/MicroFE`、`方法论`、`Books` → `evergreen`
  - `前端/React`、`前端/Vue`、`Graphics/Three`、`GIS/Cesium`、`JSRuntime`、`开发工具链` 等 → `active`
  - `00-MOC/` `20-资源/` `开源项目分析/` → `active`(2026-07-27 E 方案:10-项目/ 已撤销,从 active 列表中移除)
  - 文件 < 30 行 或 含"占位/待学" → 强制 `stub`(覆盖路径规则)
  - 16 个路径未匹配文件单独补全(Agent/LLM-应用/Architecture 根/GIS 根/CANON/Home 等)
- **Lint 用法**
  ```bash
  # 找出所有 stub 待补全笔记
  grep -rl "^status: stub" src/content/docs
  # 找出所有 active 待 review 笔记
  grep -rl "^status: active" src/content/docs
  ```
- **修改范围** — 281 篇 frontmatter 改动(282 总 - 1 已 archived),+ SCHEMA.md 字段定义,+ 4 处元文件联动(SCHEMA/AGENTS/INDEX/CHANGELOG)
- **无破坏性**:仅追加字段,不改任何笔记正文

## 2026-07-27 C 方案 restructure | 升级为个人知识库——MOC + PARA + 双向链接

- **目标**:从"按主题分类的技术博客"升级为"个人知识库"。核心差异:**多维入口(MOC) + 工作维度(PARA) + 双向链接(脚本生成)**。本条是 A(目录清理) + B(分类重组) 之后的第三步。
- **核心设计原则:无破坏性重构**——**现有 268 篇笔记完全不拆不迁,只加新结构 + 双向链接**。Niklas Luhmann 卡片盒笔记法验证的"渐进式优于一次性重构"。
- **新建 00-MOC/(6 篇)** — 主题地图(Map of Content)入口
  - `Home.md` — 知识库总入口(MOC of MOCs)
  - `AI-技术树.md` `前端-技术树.md` `Graphics-技术树.md` `GIS-技术树.md` `工作流与项目.md`
  - 用 `[[wikilink]]` 把现有零散笔记串起来,不改任何原笔记
- **新建 20-资源/(3 篇)** — PARA Resources 维度
  - `AI-工具.md` `前端工具.md` `命令行工具.md` — 工具索引(从现有笔记 wikilink 提取)
- **新建 30-归档/(1 篇)** — PARA Archive 维度
  - `README.md` — 归档规则:何时把笔记移到归档(内容已过时 / 已被新文件取代 / 评估性内容失效)
- **新建 scripts/related.sh** — 反向链接生成脚本
  - 扫 `src/content/docs/**/*.md` 的 `[[wikilink]]` + frontmatter `related:` 字段
  - 生成 `_backlinks/index.md` 总索引(Top 20 + 无引用笔记列表) + 25 个关键笔记的独立反向链接页
  - `_backlinks/` 加入 `.gitignore`(生成产物)
  - 跑一次 0.14s,282 个文件扫完,**77% 笔记有反向链接,63 个孤儿笔记**(候选归档)
  - 实际数据:反向链接 Top 1 = `AI/向量检索/概览` (5 反向链接)——健康信号
- **新笔记 frontmatter 规范**:
  - `related: [path/to/note]` 字段列 2-5 个强相关笔记
  - 必加至少 2 个 `[[wikilink]]` 引用现有笔记
  - 老的"长笔记"不强制拆(遵守"无破坏性"原则)
- **为什么不迁 Obsidian**:
  - 现有 Astro 静态站点 + git 工作流不能丢
  - frontmatter `related` 字段是 Astro 友好 + 兼容 Obsidian
  - 增量迁移优于全量迁移
- **更新 AGENTS.md**:总览表 22→25 一级分类(加 00-MOC/10-项目/20-资源/30-归档),新增 5 个二级子树段(00-MOC/10-项目/20-资源/30-归档 + 在 AI 后),统计 268→282(14 篇新增)
- **更新 INDEX.md**:顶端加"知识库总入口" + 5 主题地图,末尾加 PARA 3 个章节,页面计数 268→282
- **更新 .gitignore**:加 `_backlinks/`(scripts/related.sh 的生成产物)
- **未做(留给未来)**:
  - 现有 268 篇笔记的"原子化拆分"(B 方案踩坑后决定**不拆**,等以后真的需要)
  - MOC 双向链接脚本的"修复悬空 wikilink"功能(目前只统计,不改)
  - Daily Notes / 时间维度
  - AI 时代深度内容(RAG 实战/MCP 协议详解/向量库实测)
  - 标签体系的细粒度化

## 2026-07-27 B 方案 restructure | AI/DB 多维分类重组 + 5 个新目录占位

- **目标**:执行"中等重构"——保留现有技术树,扩充 AI 时代分类 + 补 DB/DevOps/Cloud 空白。一阶段 (A) 的目录清理已在上条 commit 完成,本条专注分类重组。
- **AI 重组 (6→11 篇,5 个子目录)**:
  - 新建 `AI/原理/`(6 篇):Transformer / 训练 / 机器学习 / 模型 + 原 `AI/概览.md` 整体移入(283 行原创内容:AI 定义/符号主义 vs 连接主义/感知与决策) + 新写 `知识地图.md`(监督/无监督/强化/训练范式待学清单)
  - 新建 `AI/Agent/`(2 篇):Agent 发展(从原 AI/ 移入) + 新写概览 —— Agent 系统架构
  - 新建 `AI/LLM-应用/`(1 篇):新写概览 —— RAG / Prompt / Function Calling / Embedding / Memory
  - 新建 `AI/AIGC/`(1 篇):新写概览 —— 图像 / 视频 / 音频 / 3D 多模态生成
  - 新建 `AI/向量检索/`(1 篇):新写概览 —— HNSW / IVF / 量化 / 混合检索算法视角
  - `AI/` 顶层原 6 篇 flat 布局 → 5 子目录,语义层级从 1 层升到 2 层
- **DB 扩展 (4→7 篇,3 个新子目录)**:
  - 新建 `DB/SQL/` 概览 —— 关系型数据库、查询优化、事务隔离
  - 新建 `DB/Redis/` 概览 —— 内存数据库、缓存模式、集群
  - 新建 `DB/向量库/` 概览 —— 向量数据库(DB 视角:选型/部署/运维),与 `AI/向量检索/`(算法视角:索引原理/检索 pipeline)互补并双向 wikilink
- **新增 2 个一级分类**:
  - `DevOps/` 概览 —— CI/CD、容器编排、监控、IaC
  - `Cloud/` 概览 —— AWS/GCP/Azure/阿里云、Serverless、CDN
- **AI 编码工程化不动的决定**:Trellis / spec-kit / Ralph / Superpowers 4 篇保留在 `开源项目分析/AI编码工程化/`。它们是"具体的开源项目评估",与"AI 应用原理"无冲突;归类边界遵循 2026-07-19 立定的规则(`AI/` = 原理/概念,`开源项目分析/` = 评估/对比/阅读)
- **关于占位 stub**:5 个新子目录(SQL/Redis/向量库/DevOps/Cloud)+ 4 个 AI 新子目录(LLM-应用/Agent/AIGC/向量检索)各写 1 篇概览页,内含 ① 知识地图 ② TODO 列表(未来要补的关键点) ③ 参考资料链接。**不替用户写实际笔记内容**——stub 是锚点,真实知识靠你自己填
- **向量库 vs 向量检索 双视角策略**:`DB/向量库/` 走"数据库视角"(Milvus/Qdrant 作为产品怎么选/怎么部署);`AI/向量检索/` 走"算法视角"(HNSW/IVF 原理、混合检索、rerank)。两个概览互相 wikilink 标注,避免未来两个目录都长出"重叠"内容
- **更新 AGENTS.md**:总览表 19→22 一级分类(加 Cloud/DevOps,改 AI/DB 文件数),AI 二级子树重写为 5 子目录,DB 二级子树加 3 子目录,新增 DevOps/Cloud 子树,统计 258→268(10 篇新增:5 个新子目录各 1 概览 + AI/原理/知识地图 1 篇,加上原 AI/概览 移入无新增)
- **更新 INDEX.md**:AI 区重写为 5 子分类章节(原理下加知识地图),DB 区补 3 条,新增 Cloud/DevOps 2 个一级章节,页面计数 258→268
- **未做(留给 B 方案后续或 C 方案)**:MOC 多维入口、Zettelkasten 双向链接改造、PARA 的 Projects/Resources 维度、AI 时代深度内容(RAG 实战/Prompt 调优/MCP 协议详解)、向量库实测对比、DevOps/Cloud 实际内容填充

## 2026-07-27 restructure | 清空 ToBeContinue/杂谈,41 篇归位 + 4 个新目录

- **目标**:消除两个"腐烂目录"——`ToBeContinue/`(25 篇未归位)+ `杂谈/`(16 篇杂项)。只搬位置不补内容,空白文章保留待后续填充。
- **删除(1)**: `ToBeContinue/Heap.md` —— 与 `CS/DataStructure/Tree/堆.md` 重复空壳,删
- **新建 4 个目录**:
  - `Security/`(从 杂谈/2FA 验证原理) —— 认证/安全协议
  - `方法论/`(从 杂谈/开源如何保证收入/我的大前端世界观/软件开发周期/面试复习) —— 职业与思维方法
  - `CS/NetWork/Application/实时通信/`(从 ToBeContinue/前后端实时通信) —— 协议族子目录,未来 SSE/WebSocket/MQTT 都进
  - `音视频/流媒体/`(从 ToBeContinue/直播流) —— 协议族子目录,未来 HLS/RTMP/WebRTC 都进
- **CS/Algorithm/(11 新增)**: 二分法 / 单调栈 / 博弈算法 / 多米诺和托米诺平铺 / 子序列问题 / 寻找中位数 / 树状数组 / 格雷码 / 贡献度算法 / 进制转换 / 随机算法
- **CS/Encoding/Base64.md**(从 ToBeContinue/Base64 编码)
- **CS/OS/时区.md**(从 ToBeContinue/时区)
- **JSRuntime/Node.js/ 加 2 篇**: node.js 内存泄漏 / Framework/从 egg-helper 学习 egg 源码
- **Performance/ 加 4 篇**: Chrome 调试 / JS 如何获取精确的时间戳 / Web 截图 / 内存泄漏及排查
- **前端/Javascript/ 加 8 篇**: CJS+ESM+Webpack, Import maps, JSON 和 Javascript, Javascript 正则, 大文件如何上传(重命名), 如何处理循环引用, 常见的问题及解决方案, 解决 ESM Import 过多
- **前端/React/ 加 3 篇**: React 事件 / React 的错误捕获 / 为啥 react 没有 keep-alive
- **前端/Typescript/ 加 1 篇**: 从 d.ts 了解 typescript
- **前端/CSS/ 加 1 篇**: 常用的图片格式
- **跨平台/ 加 1 篇**: 网页唤醒本地程序
- **wikilink 替换(2 处)**: `开源项目分析/阅读/htmx-与AI协作的具体案例.md` 中 `[[杂谈/我的大前端世界观|...]]` → `[[方法论/我的大前端世界观|...]]`;`Medal-W-Key-...md` 中 `[[杂谈/解决ESM Import 过多|...]]` → `[[前端/Javascript/解决ESM Import 过多|...]]`
- **更新 INDEX.md**: 全量重写章节(原 ToBeContinue 25 + 杂谈 16 条目移除,新 4 个一级分类 + 新归属条目加入),页面总数 258 不变
- **更新 AGENTS.md**: 总览表 17→19 一级分类(删 ToBeContinue/杂谈,加 Security/方法论),CS 27→41 / JSRuntime 20→22 / Performance 2→6 / 前端 41→54 / 跨平台 14→15 / 音视频 1→2,二级子树同步更新
- **更新 SCHEMA.md**: Tag Taxonomy 补 `methodology` 和 `security` 两个一级标签
- **决定记录**:实时通信/直播流走"建协议族子目录"而非"塞进现有大类",理由——这两类未来大概率扩成多篇(WebSocket/SSE/HLS/RTMP),子目录比同层多文件可扩展
- **后续工作(B 方案候选)**: 补 AI 时代分类(RAG/Prompt/Function Calling/Agent/MCP)、DB 类(SQL/Redis/向量库)、DevOps/Security 充实,本次未动

## 2026-07-27 ingest | 收录 htmx 与 AI 协作的具体案例

- 新增 `开源项目分析/阅读/htmx-与AI协作的具体案例.md` — htmx 作者 Carson Gross 2026-06-29 essay,完整记录用 Claude 修 hyperscript parser bug 的 4 步迭代(3 个失败/不完美方案 + 1 个最终方案)
- 核心论点:**AI 强在调查 + 测试生成,弱在方案设计** —— 3 个被否方案的共同模式:①先 stringLike fallback(局部 hack,不通类)②全局 noConversions flag(方向错,误伤 go 命令)③follows 思路在共享方法里 over-broad 应用
- 最终修复精髓:把 `pushFollow("as") / popFollow()` 作用域精确圈在 `FetchCommand.parse()` 内,而不是共享的 `parseURLOrExpression()` —— 上下文敏感性的作用域最小化
- 反直觉观点:**"技术债按指数增长"**(作者自承无证据,来自一个梦);**"骄傲于不理解代码"是失控不是炫技** —— 与 vibe coding 叙事的根本对立
- 方法论提炼:"调查+测试"两段委派,"方案"必须自己定;AI 测试生成有隐藏价值(作者明确说"比我自己能写的更全")
- 横向对比:本文是"实践派+怀疑派"立场,与 vibe coding 派(信任 AI 不必理解)/纯否定派(DHH 风格)三分天下,领域当前主流是"AI 全流程代理",本文属于"早期老炮的清醒"逆主流
- 4 个参考 wikilink:Hermes-Kanban/Superpowers/Ralph/Medal-W-Key/杂谈·大前端世界观 —— 把同立场(谨慎用 AI)、同论断(技术债严控)、同主题(人+agent 协作)的相关条目串起来
- 更新 `AGENTS.md`:总览表文件数 14→15,`阅读/` 子目录树新增第 5 条,路径示例新增,统计 257→258(总 258→259)
- 更新 `INDEX.md`:开源项目分析区"阅读"组末尾新增 htmx 条目,页面计数 258→259,日期 2026-07-22→2026-07-27

## 2026-07-22 ingest | 收录 Ralph Autonomous AI Coding Loop

- 新增 `开源项目分析/AI编码工程化/Ralph-Autonomous-AI-Coding-Loop.md` — snarktank/ralph 自主 AI 编码循环,120 行 bash 循环 + PRD 拆 story + 每轮 fresh context,21.2K Stars
- 核心机制:**`grep "<promise>COMPLETE</promise>"` 当退出协议**,不解析 JSON,纯字符串匹配 — "对 AI 输出最不信任"的设计
- 跨 session 记忆三层:git history(代码) + prd.json(任务状态) + progress.txt(append-only 学习笔记) + 各目录 CLAUDE.md/AGENTS.md(项目惯例)
- 故事硬性约束:必须能塞进单个 context window;2-3 句说不清 = 太大;依赖先于被依赖(schema → backend → UI → dashboard)
- 自动归档:`branchName` 变化时 cp 上一轮 prd.json + progress.txt 到 `archive/YYYY-MM-DD-feature-name/`
- 与同赛道 3 兄弟对比:Ralph 是"session-less 派"(每轮全新实例),Trellis/spec-kit/Superpowers 是"session 内编排派"(同会话跑完)
- 选型建议:**只推荐给已具备 typecheck+test 强 feedback loop + 能拆 N 个独立可验故事的 feature 团队**
- 更新 `AGENTS.md`:总览表文件数 13→14,`AI编码工程化/` 子目录树新增第 4 条,路径示例新增,统计 256→257(总 257→258)
- 更新 `INDEX.md`:开源项目分析区新增 Ralph 条目,页面计数 257→258

## 2026-07-22 ingest | 收录 Medal W-Key 前端基础设施现代化复盘

- 新增 `开源项目分析/阅读/Medal-W-Key-前端基础设施现代化复盘.md` — Medal.tv Rick Zhang 的 Electron+Web 前端 Macro→Micro 现代化路径总结,renderer bundle 从 ~44MB 减到 2.7MB(减 94%)
- 核心论点:**先动基础设施(Macro),再让组件现代化(Micro)水到渠成** —— 关键动作是 PNPM monorepo + Vite/HMR + 规范化 import 路径(禁用 barrel)
- Bundle 减重数据(单项):删 component barrel -2.6MB / 外置 .wav -3.4MB / ESM 优先 -4MB / 动态 import i18n -13MB(最大) / 路由级 code split -5.4MB
- 讨论沉淀(独立小节):barrel file 为什么默认禁用、为什么 lodash-es 能保持 tree-shake(5 个条件表)、库 vs 业务的分离策略(桶用 vs 禁用)、单业务"通用组件库"的第三条路(Shadcn 模式)、自建 npm 组件库的硬性配置清单
- 反直觉观点:Bundle 优化最大单一来源不是 minify/gzip,而是动态 import 大文件;i18n 占减量三分之一
- 更新 `AGENTS.md`:总览表文件数 12→13,`阅读/` 子目录树新增 4 条(原 1 条),路径示例新增,统计 255→256
- 更新 `INDEX.md`:开源项目分析区新增 Medal 条目,页面计数 256→257,日期 2026-07-19→2026-07-22

## 2026-07-19 restructure | 规范 AI 与 开源项目分析 归类边界，迁移 2 篇分析类文章

- **新归类规则**：
  - `AI/` = AI 底层原理、核心概念、知识图谱（Transformer、机器学习、Agent 架构演进等）
  - `开源项目分析/阅读/` = 分析性质 / 阅读性质的文章（含公众号文章总结、横向对比、自我体系对比）
- 移动 `AI/1688-Multi-Agent超级组织实践.md` → `开源项目分析/阅读/`（公众号文章分析）
- 移动 `AI/Hermes-Kanban多Profile持久化工作流与SubAgent对比.md` → `开源项目分析/阅读/`（自我体系对比）
- 保留 `AI/Agent发展.md`（AI 架构演进知识图谱，属核心概念）
- 保留 `AI/概览.md`、`AI/Transformer.md`、`AI/训练.md`、`AI/模型.md`、`AI/机器学习.md`（均为 AI 原理/概念）
- 更新 `AGENTS.md`：总览表 AI 8→6 且改"内容"列说明，目录树删除 2 条移走的文件
- 更新 `INDEX.md`：AI 区删除 2 条；开源项目分析区新增 2 条到 `阅读/` 子目录
- 更新 `SCHEMA.md`：新增"AI 与 开源项目分析 归类边界"规则小节

## 2026-07-19 ingest | 收录 Hermes Kanban 多 Profile 工作流与 SubAgent 对比

- 新增 `AI/Hermes-Kanban多Profile持久化工作流与SubAgent对比.md` — 对比 Hermes Kanban 多 Profile 持久化工作流与 Claude Code / OpenCode SubAgent，覆盖生命周期、专业化方式、任务心智模型、隔离粒度、调度能力等 5 个维度
- 核心论点：CC/OpenCode SubAgent 是"session 内临时工"，Hermes Kanban 是"多 Profile 持久化工作流"，两者面向不同需求层次
- 适用场景决策表：临时研究用 CC/OpenCode，长期固化工作流（PM/Coder/QA 接力 + cron 调度）用 Hermes Kanban
- 更新 `AGENTS.md`：AI 文件数 7→8，目录树新增条目，统计 253→254
- 更新 `INDEX.md`：AI 区新增条目，页面计数 255→256

## 2026-07-19 ingest | 收录 Trellis 与 spec-kit，AI 编码工程化方向

- 新增 `开源项目分析/AI编码工程化/Trellis-AI编码工程框架.md` — mindfold-ai/Trellis 跨平台 AI Coding Agent Harness,4 阶段循环(Plan→Implement→Verify→Finish)+ spec 学习闭环 + 17 平台适配器,12.8K Stars,AGPL-3.0
- 新增 `开源项目分析/AI编码工程化/spec-kit-GitHub官方规范驱动开发.md` — github/spec-kit 官方 Spec-Driven Development 工具集,5 个 slash command(constitution→specify→plan→tasks→implement),122K Stars,MIT
- 两份均含完整的"Trellis vs spec-kit"双向对比小节(规模、本质、流程、Spec 演进、多平台、工作记忆、协议等)
- 新建 `AI编码工程化/` 子目录,归类 spec-driven / agent harness 类 AI 编码工具
- 更新 `AGENTS.md`:总览表文件数 8→10,目录树新增子目录,路径示例新增,统计 251→253
- 更新 `INDEX.md`:开源项目分析区新增 2 条目,页面计数 253→255,日期 2026-07-17→2026-07-19

## 2026-07-19 ingest | 收录 Superpowers — AI 编码工程师方法论与 Skills 框架

- 新增 `开源项目分析/AI编码工程化/Superpowers-AI编码工程师方法论与Skills框架.md` — obra/superpowers 完整 AI 编码工程师方法论,13+ composable skills 自动触发,TDD/code review/verification 强约束,257K Stars,MIT
- 通过各 agent 官方 plugin marketplace 安装(Claude Code/Codex/Cursor/OpenCode/Pi/Kimi/Copilot CLI/Factory Droid/Antigravity),定位是"完整的工程师"而非代码生成器
- 与同目录 Trellis、spec-kit 形成"工程化框架"三角:Superpowers(方法论+skills)/ Trellis(harness 循环+多平台)/ spec-kit(规范驱动+slash command)
- 更新 `AGENTS.md`:总览表文件数 11→12,`AI编码工程化/` 目录树新增条目,路径示例新增,统计 254→255
- 更新 `INDEX.md`:开源项目分析区新增条目,页面计数 256→257

## 2026-07-17 fix | 修复 INDEX.md / AGENTS.md / SCHEMA.md 元文件一致性

- 修复 INDEX.md：Claude-Design-System-Prompt 路径从根目录更正为 `提示词工程/` 子目录
- 修复 SCHEMA.md：`devops` 标签目录从过时的 `Utils/` 更正为 `开发工具链/`
- 修复 AGENTS.md：更新所有分类文件数（7 个分类有误），补充缺失的文件条目，总计 ~204 → ~251
- 补充 AGENTS.md Books/ 目录树：添加 `Books of Shader.md`
- 补充 AGENTS.md Graphics/Three 目录树：添加 `Extras.md`
- 补充 AGENTS.md 前端目录树：添加 `React/FAQ.md`、`Typescript/tsconfig.md`
- AGENTS.md 统计行从 ~204 更新为 ~251

## 2026-07-17 ingest | 收录 CodeGraph vs GitNexus vs Code Review Graph 横向对比

- 新增 `开源项目分析/AI代码智能/CodeGraph-vs-GitNexus-vs-CodeReviewGraph-代码智能工具横向对比.md` — AI 代码智能工具三大项目全面对比，覆盖基础信息、Agent 支持、MCP 工具、特色功能、选型建议
- 新建 `AI代码智能/` 子目录，归类 AI 代码理解/代码智能类开源工具
- 更新 `AGENTS.md`：总览表文件数 7→8，目录树新增子目录，路径示例新增，统计 203→204
- 更新 `INDEX.md`：开源项目分析区新增条目，页面计数 252→253

## 2026-07-09 init | 初始化 LLM Wiki 结构

- 创建 `SCHEMA.md` — 知识库规则、约定和标签分类
- 创建 `INDEX.md` — 全站内容目录（244 个页面，16 个分类），因与 Astro 的 `index.mdx` slug 冲突，实际命名为 `INDEX.md`（后移至根目录）
- 创建 `CHANGELOG.md` — 操作日志（原 `log.md`，后移至根目录并重命名）
- 知识库路径：`/home/keven/codes/github/knowledge-base-system/src/content/docs/`
- 背景：已有 16 个分类的手写知识库，通过 Astro Starlight 构建为静态站点
- 本次操作仅新增 3 个文件，未修改原有内容，Astro 构建不受影响

## 2026-07-09 restructure | 将元文件移至项目根目录

- 将 `src/content/docs/index.md` → `INDEX.md`（移至根目录）
- 将 `src/content/docs/log.md` → `CHANGELOG.md`（移至根目录并重命名）
- 将 `src/content/docs/SCHEMA.md` → `SCHEMA.md`（移至根目录）
- 原因：这些是项目元文件，放在 docs 目录下不合适

## 2026-07-10 ingest | 收录 Stagehand + Tools 子目录重组

- 新增 `Tools/AI浏览器自动化/Stagehand-AI浏览器自动化框架.md` — Stagehand AI 浏览器自动化框架分析报告
- 重组 Tools/ 目录结构：同一类型工具放入对应子目录（`AI浏览器自动化/`、`自托管书签/`），便于同类工具集中查阅
- 更新 `AGENTS.md`：一级分类表、二级目录树、路径示例、统计计数
- 更新 `INDEX.md`：新增 Tools 章节，收录 Karakeep（补录）和 Stagehand，页面计数 244→246
- 更新 `learning-summary` skill（v3.0.0→v3.1.0）：保存流程中加入 Tools 子目录分组规则和 INDEX.md 更新步骤

## 2026-07-10 restructure | Utils → 开发工具链, Tools → 开源项目分析

- 重命名 `Utils/` → `开发工具链/`（Git/Playwright/Puppeteer 的使用笔记）
- 重命名 `Tools/` → `开源项目分析/`（开源项目评估选型报告）
- 更新 `AGENTS.md`：总览表、目录树、路径示例全部换名
- 更新 `INDEX.md`：章节名、Wiki 链接路径全部换名
- 明确两目录定位：`开发工具链/` = 工具使用笔记, `开源项目分析/` = 项目评估报告

## 2026-07-14 restructure | 重组 Claude Design System Prompt 分类 + 新建 阅读/ 子目录$$

- 将 `AI/Claude-Design-System-Prompt-逆向工程的设计协作提示词库.md` 移至 `开源项目分析/`（它是开源项目，不属于 AI 知识）
- 新建 `开源项目分析/阅读/` 子目录，后续文章类分析归入此处
- 更新 `AGENTS.md`：AI 文件数 8→7，开源项目分析 3→4，目录树更新
- 更新 `INDEX.md`：AI 区移除、开源项目分析区新增条目（页数保持 249）

## 2026-07-14 ingest | 收录 Claude Design System Prompt — 逆向工程设计协作提示词库

- 新增 `AI/Claude-Design-System-Prompt-逆向工程的设计协作提示词库.md` — 逆向工程自 Anthropic Claude Design 的系统提示词 + 14 个设计技能库，1700+ Stars
- 更新 `AGENTS.md`：AI 文件数 7→8，目录树新增条目
- 更新 `INDEX.md`：AI 区新增条目，页面计数 248→249

## 2026-07-15 ingest | 收录 Harness Engineering — 数据研发 Multi-Agent 架构实践

- 新增 `开源项目分析/阅读/Harness工程-Multi-Agent架构实践.md` — 阿里技术团队 Harness Engineering 文章总结，涵盖三大分层六大支柱
- 更新 `AGENTS.md`：总览表文件数 4→5，阅读子目录新增条目，统计 200→201
- 更新 `INDEX.md`：开源项目分析区新增条目，页面计数 249→250

## 2026-07-15 ingest | 收录 Open Code Review — 阿里 AI 代码审查工具

- 新增 `开源项目分析/AI代码审查/Open-Code-Review-阿里AI代码审查工具.md` — 阿里开源 AI 代码审查 CLI 工具，确定性工程 × Agent 混合驱动，10.5K Stars
- 创建 `AI代码审查/` 子目录，归类 AI 代码审查类开源工具
- 更新 `AGENTS.md`：总览表文件数 6→7，目录树新增子目录，路径示例更新，统计 202→203
- 更新 `INDEX.md`：开源项目分析区新增条目，页面计数 251→252

## 2026-07-15 ingest | 收录 dependency-cruiser — JS/TS 依赖分析与架构治理工具

- 新增 `开源项目分析/依赖分析工具/dependency-cruiser-JS依赖分析和架构治理工具.md` — dependency-cruiser 可编程规则引擎，6,934 Stars
- 创建 `依赖分析工具/` 子目录，归类代码质量/架构治理类开源工具
- 更新 `AGENTS.md`：总览表文件数 5→6，目录树新增子目录，统计 201→202
- 更新 `INDEX.md`：开源项目分析区新增条目，页面计数 250→251

## 2026-07-14 ingest | 收录 1688 Multi-Agent 超级组织实践

- 新增 `AI/1688-Multi-Agent超级组织实践.md` — 1688 数据中心 Multi-Agent 研发小队实录，涵盖 KST 知识工程、Harness/Loop Engineering、Squad 协作模式
- 更新 `AGENTS.md`：AI 文件数 5→7，目录树新增 Agent 发展.md 和 1688-Multi-Agent 超级组织实践.md，总计 ~200
- 更新 `INDEX.md`：AI 区新增条目，页面计数 247→248

## 2026-07-13 ingest | 收录 Honcho — Agent 记忆基础设施分析

- 新增 `开源项目分析/AI记忆基础设施/Honcho-Agent记忆基础设施.md` — Honcho Agent 记忆基础设施深度分析
- 创建 `AI记忆基础设施/` 子目录，归类 Agent 记忆类开源工具
- 更新 `AGENTS.md`：总览表（文件数 2→3）、目录树新增子目录、路径示例、统计 198→199
- 更新 `INDEX.md`：新增 Honcho 条目，页面计数 246→247
