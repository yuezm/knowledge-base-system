---
title: 知识库索引
description: 全站内容目录，按分类列出所有页面
sidebar:
  hidden: true
---

# 知识库索引

> 内容目录。共 **306** 个页面（含 Home.md），按分类列出。最后更新：2026-12-30
>
> **status 字段**(2026-07-27 D 方案引入): 每篇笔记 frontmatter 标记 `evergreen`(知识稳定 35 篇) / `active`(仍在演进 187 篇) / `stub`(待补全 81 篇) / `archived`(归档 0 篇)。可通过 `grep -rl "^status: stub" src/content/docs` 找出待补全笔记列表。

## 知识库总入口

- [[00-MOC/Home|知识库总入口]] — 所有主题地图的入口(MOC of MOCs)

## 主题地图

- [[00-MOC/AI-技术树|AI 技术树]] — AI 知识地图
- [[00-MOC/前端-技术树|前端技术树]] — 前端工程地图
- [[00-MOC/Graphics-技术树|Graphics 技术树]] — 图形学地图
- [[00-MOC/GIS-技术树|GIS 技术树]] — 地理信息地图
- [[00-MOC/工作流与项目|工作流与项目]] — 项目/工具/归档入口

## AI - 人工智能

### 原理（AI 底层原理，不依赖 LLM）

- [[AI/原理/概览|概览]] — AI 定义 / 符号主义 vs 连接主义 / 感知与决策（283 行原创）
- [[AI/原理/知识地图|知识地图]] — 监督 / 无监督 / 强化 / 训练范式 待学清单
- [[AI/原理/Transformer|Transformer]]
- [[AI/原理/训练|AI 训练全解：从预训练到后训练]]
- [[AI/原理/机器学习|机器学习]]
- [[AI/原理/模型|模型]]

### LLM-应用（LLM 工程化技术）

- [[AI/LLM-应用/概览|概览]] — RAG / Prompt / Function Calling / Embedding / Memory

### Agent（Agent 系统）

- [[AI/Agent/概览|概览]] — MCP / Tool Use / 工作流 / 记忆
- [[AI/Agent/Agent发展|AI 系统演进]]
- [[AI/Agent/语音输入对比|语音输入对比]] — 14 款 Agent 工具语音实现横向对比（端到端 vs STT）

### AIGC（多模态生成）

- [[AI/AIGC/概览|概览]] — 图像 / 视频 / 音频 / 3D

### 向量检索（算法视角）

- [[AI/向量检索/概览|概览]] — HNSW / IVF / 量化 / 混合检索

## Architecture - 架构设计

- [[Architecture/Build/SourceMap|SourceMap]]
- [[Architecture/MicroFE/微前端|微前端]]
- [[Architecture/Monorepo/Lerna|Lerna]]
- [[Architecture/SPA VS MPA|SPA VS MPA]]
- [[Architecture/Separation/前后端分离|前后端分离]]
- [[Architecture/权限设计|权限设计]]
- [[Architecture/架构|架构]]
- [[Architecture/测试/概览|测试]]

## Books - 读书笔记

- [[Books/Books of Shader|Books of Shader]]
- [[Books/编程珠玑|编程珠玑]]

## Browser - 浏览器

- [[Browser/Performance|Devtools之Performance]]
- [[Browser/浏览器多进程模型|浏览器多进程模型]]
- [[Browser/浏览器指纹|浏览器指纹]]

## Cloud - 云计算

- [[Cloud/概览|概览]] — AWS/GCP/Azure/阿里云、Serverless、CDN（占位）

## CS - 计算机基础

- [[CS/Algorithm/二分法|二分法]]
- [[CS/Algorithm/单调栈|单调栈]]
- [[CS/Algorithm/博弈算法|博弈算法]]
- [[CS/Algorithm/多米诺和托米诺平铺|多米诺和托米诺平铺]]
- [[CS/Algorithm/子序列问题|子序列问题]]
- [[CS/Algorithm/寻找中位数|寻找中位数]]
- [[CS/Algorithm/树状数组|树状数组]]
- [[CS/Algorithm/格雷码|格雷码]]
- [[CS/Algorithm/贡献度算法|贡献度算法]]
- [[CS/Algorithm/进制转换|进制转换]]
- [[CS/Algorithm/随机算法|随机算法]]
- [[CS/Algorithm/压缩算法|压缩算法]]
- [[CS/Algorithm/快速幂|树形常用算法]]
- [[CS/Algorithm/树形常用算法|树形常用算法]]
- [[CS/Algorithm/线形常用算法|线形常用算法]]
- [[CS/Algorithm/DP/经典扔鸡蛋|经典扔鸡蛋]]
- [[CS/Algorithm/DP/股票算法|股票算法]]
- [[CS/DataStructure/Linear/位图|位图]]
- [[CS/DataStructure/Linear/线形|线形]]
- [[CS/DataStructure/Map/图形|图形]]
- [[CS/DataStructure/Tree/单词查找树|单词查找树]]
- [[CS/DataStructure/Tree/堆|堆]]
- [[CS/DataStructure/Tree/并查集|并查集]]
- [[CS/DataStructure/Tree/构建树|构建树]]
- [[CS/DataStructure/Tree/树形|树形]]
- [[CS/数学|数学]]
- [[CS/Docker/Docker|Docker]]
- [[CS/Encoding/Base64|Base64]]
- [[CS/Encoding/BOM|BOM]]
- [[CS/Encoding/Unicode|Unicode]]
- [[CS/NetWork/Application/GRPC/GRPC|GRPC]]
- [[CS/NetWork/Application/HTTP/HTTP|HTTP]]
- [[CS/NetWork/Application/HTTP/HTTP状态码|HTTP状态码]]
- [[CS/NetWork/Application/HTTP/RESTful API|RESTFUL]] — RESTFUL API
- [[CS/NetWork/Application/HTTP/URI、URL、URN、Data URI、Object URL|URI、URL、URN、Data URI、Object URL]]
- [[CS/NetWork/Application/实时通信/前后端实时通信|前后端实时通信]]
- [[CS/NetWork/Network|HTTP]]
- [[CS/OS/Linux|Linux]]
- [[CS/OS/OS|OS]]
- [[CS/OS/时区|时区]]
- [[CS/OS/Ubuntu/包管理|包管理]] — 包管理.md

## DB - 数据库

- [[DB/MongoDB/API|API]]
- [[DB/MongoDB/MongoDB|MongoDB]]
- [[DB/MongoDB/权限|权限]]
- [[DB/MongoDB/索引|索引]]
- [[DB/SQL/概览|SQL 概览]] — 关系型数据库、查询优化、事务（占位）
- [[DB/Redis/概览|Redis 概览]] — 内存数据库、缓存模式（占位）
- [[DB/向量库/概览|向量库概览]] — Milvus / Qdrant / Weaviate / pgvector（DB 视角）

## DevOps - 运维与基础设施

- [[DevOps/概览|概览]] — CI/CD、容器编排、监控、IaC（占位）

## GIS - 地理信息系统

- [[GIS/Cesium/Camera|Camera]]
- [[GIS/Cesium/Entity|Entity]]
- [[GIS/Cesium/Events|Events]]
- [[GIS/Cesium/Imagery|Imagery]]
- [[GIS/Cesium/Material|Material]]
- [[GIS/Cesium/Model|Model]]
- [[GIS/Cesium/Particle|Particle]]
- [[GIS/Cesium/Plugins|Plugins]]
- [[GIS/Cesium/Post Processing|Post Processing]]
- [[GIS/Cesium/Property|Property]]
- [[GIS/Cesium/Terrain|Terrain]]
- [[GIS/Cesium/Viewer|Viewer]]
- [[GIS/Cesium/Widget|Widget]]
- [[GIS/Cesium/坐标和投影|坐标和投影]]
- [[GIS/FAQ|FAQ]]
- [[GIS/Leaflet/Layer|Layer]]
- [[GIS/Leaflet/投影|投影]]
- [[GIS/Leaflet/源码学习|源码学习]]
- [[GIS/坐标系|坐标系]]
- [[GIS/数据模型/3D Tiles|3D 瓦片]]
- [[GIS/数据模型/Tiles|瓦片]]
- [[GIS/数据模型/概览|GIS 数据]]
- [[GIS/概览|概览]]

## Graphics - 图形学

- [[Graphics/Babylon/Algebra|Algebra]]
- [[Graphics/Babylon/Animation|Animation]]
- [[Graphics/Babylon/AssetsManager|AssetsManager]]
- [[Graphics/Babylon/Audio|Audio]]
- [[Graphics/Babylon/Camera|Camera]]
- [[Graphics/Babylon/Engine|Engine]]
- [[Graphics/Babylon/Light|Light]]
- [[Graphics/Babylon/Material|Material]]
- [[Graphics/Babylon/Mesh|Mesh]]
- [[Graphics/Babylon/Particle|Particle]]
- [[Graphics/Babylon/Scene|Scene]]
- [[Graphics/Babylon/SceneLoader|SceneLoader]]
- [[Graphics/Babylon/Shadow|Shadow]]
- [[Graphics/Babylon/Sprite|Sprite]]
- [[Graphics/Babylon/Vec|Vector]]
- [[Graphics/CANON/API|API]]
- [[Graphics/Three/Addons|Addons]]
- [[Graphics/Three/Animation|动画]]
- [[Graphics/Three/Camera|Camera]]
- [[Graphics/Three/Controls|Controls]]
- [[Graphics/Three/Extras|Extras]]
- [[Graphics/Three/GUI|GUI]]
- [[Graphics/Three/Geometory|Geometry]]
- [[Graphics/Three/Helper|Helper]]
- [[Graphics/Three/Light|Light]]
- [[Graphics/Three/Loader|Loader]]
- [[Graphics/Three/Material|Material]]
- [[Graphics/Three/Mesh|Mesh]]
- [[Graphics/Three/Model|模型]]
- [[Graphics/Three/Other|其他]]
- [[Graphics/Three/QA|QA]]
- [[Graphics/Three/Renderer|Renderer]]
- [[Graphics/Three/Scene|Scene]]
- [[Graphics/Three/Texture|纹理]]
- [[Graphics/Three/Three|Three]]
- [[Graphics/Three/Transform|变换]]
- [[Graphics/WebGL/API|API]]
- [[Graphics/WebGL/GLSL|GLSL]]
- [[Graphics/WebGL/概览|概览]]
- [[Graphics/WebGPU/WGSL|WGSL]]
- [[Graphics/WebGPU/概览|WebGPU]]
- [[Graphics/WebGPU/渲染管线|渲染管线]]
- [[Graphics/WebGPU/计算管线|计算管线]]
- [[Graphics/图形学|图形学]]

## JSRuntime - JS 运行时

- [[JSRuntime/Deno/JSR|JSR]]
- [[JSRuntime/Javascript运行时|Javascript运行时]]
- [[JSRuntime/Node.js/API/Error|Error]]
- [[JSRuntime/Node.js/API/Module|Module]]
- [[JSRuntime/Node.js/API/buffer|buffer]]
- [[JSRuntime/Node.js/API/child_process|child_process]]
- [[JSRuntime/Node.js/API/cluster|cluster]]
- [[JSRuntime/Node.js/API/console|console]]
- [[JSRuntime/Node.js/API/process|process]]
- [[JSRuntime/Node.js/API/string_decoder|string_decoder]]
- [[JSRuntime/Node.js/API/timer|timer]]
- [[JSRuntime/Node.js/CommonJS|CommonJS]]
- [[JSRuntime/Node.js/Deploy/node使用docker部署|node使用docker部署]]
- [[JSRuntime/Node.js/Framework/Egg|Egg]]
- [[JSRuntime/Node.js/Framework/从egg-helper学习egg源码|从egg-helper学习egg源码]]
- [[JSRuntime/Node.js/node.js内存泄漏|node.js内存泄漏]]
- [[JSRuntime/Node.js/Node.js 特性|Node.js 特性]]
- [[JSRuntime/Node.js/Packages/NPM|NPM]]
- [[JSRuntime/Node.js/Packages/PNPM|PNPM]]
- [[JSRuntime/Node.js/Packages/Yarn|Yarn]]
- [[JSRuntime/Node.js/Packages/npm和yarn的区别|npm和yarn的区别]]
- [[JSRuntime/Node.js/Packages/package.json|package.json]]

## Performance - 性能优化

- [[Performance/Chrome调试|Chrome调试]]
- [[Performance/Javascript优化|Javascript优化]]
- [[Performance/JS如何获取精确的时间戳|JS如何获取精确的时间戳]]
- [[Performance/Web截图|Web截图]]
- [[Performance/内存泄漏及排查|内存泄漏及排查]]
- [[Performance/preload, prefetch, prerender|preload, prefetch, prerender]]

## Security - 安全

- [[Security/2FA验证原理|2FA验证原理]]

## 方法论 - 思考与职业

- [[方法论/开源如何保证收入|开源如何保证收入]]
- [[方法论/面试复习|面试复习]]
- [[方法论/软件开发周期|软件开发周期]]
- [[方法论/我的大前端世界观|我的大前端世界观]]
- [[方法论/工作经验SOP化|工作经验 SOP 化]]
- [[方法论/解决问题的方法论|解决问题的方法论]] — 问题陈述五要素 / 四类问题分型 / 假设驱动与最小验证 / 根因修复与复盘

## 开发工具链 - 工具链与使用笔记

- [[开发工具链/Git/Git hooks husky lint-staged|Git hooks husky lint-staged]]
- [[开发工具链/Git/Git原理|Git 原理]]
- [[开发工具链/Git/Git命令|Git]]
- [[开发工具链/Git/Git工作流|Git工作流]]
- [[开发工具链/Playwright/Playwright|Playwright]]
- [[开发工具链/Puppetter/Puppetter优化|Puppetter优化]]

## 开源项目分析 - 开源项目评估与选型

- [[开源项目分析/自托管书签/Karakeep-自托管书签全能工具|Karakeep — 自托管书签全能工具]]
- [[开源项目分析/AI浏览器自动化/Stagehand-AI浏览器自动化框架|Stagehand — AI 浏览器自动化框架]] — Browserbase 的浏览器 agent SDK；v4 已完全脱离 Playwright（依赖层实测无 playwright），自研 CDP + 扩展，三原语 observe/act/extract，24,323 Stars，MIT
- [[开源项目分析/AI浏览器自动化/AI浏览器自动化赛道对比|AI 浏览器自动化赛道对比]] — **八家全景**（Playwright / Stagehand / browser-use / browser-harness / BrowserSkill / chrome-devtools-mcp / playwright-mcp / ego-lite）收敛为四个范式：确定性驱动 / SDK 编排 / 已登录真浏览器桥接 / 自带内核的 agent 原生浏览器；含五个关键分歧点与选型建议，附 qa-use 参考实现评估
- [[开源项目分析/AI浏览器自动化/BrowserSkill-复用真实登录态浏览器给Agent|BrowserSkill — 复用真实登录态浏览器给 Agent]] — 腾讯开源 bsk CLI + Chromium 扩展：Agent Window 沙箱 + 显式 tab borrow 归还协议 + request-help 人机接力，harness 无关（官方支持 Hermes Agent），4,259 Stars，MIT
- [[开源项目分析/AI浏览器自动化/ego-lite-自带AI原生内核的浏览器|ego-lite — 自带 AI 原生内核的浏览器]] — CitroLabs 的 agent 原生 Chromium：**它自己就是那个浏览器**（不是驱动别人的浏览器），内核级改快照 + 标签页所有权，`ego-browser nodejs` 一次提交一段 JS、配一份 Skill 接任意 harness（官方 topics 含 hermes-agent）；27,061 Stars（8 个月），仓库 MIT 但**浏览器本体闭源**、仅 macOS/Windows；关键澄清：Space 隔离**只隔离控制权与标签页，不隔离 cookie**（profile 才是登录态分区）
- [[开源项目分析/AI记忆基础设施/Honcho-Agent记忆基础设施|Honcho — Agent 记忆基础设施]]
- [[开源项目分析/提示词工程/Claude-Design-System-Prompt-工程的设计协作提示词库|Claude Design System Prompt]] — 逆向工程设计协作提示词库，1700+ Stars，14 个设计技能
- [[开源项目分析/提示词工程/AI时代的思维框架-潜空间地形模型与提示技巧|AI 时代的思维框架 — 潜空间地形模型与提示技巧]] — LINUX DO 论坛长文（Henry_He）：把 LLM 多步生成类比为非平衡统计力学中「地形上的小球」，KV Cache 即地形，导出语义漂移/注意力稀释/语义惯性/语义壁垒/相变/特征纠缠 6 条性质与显式配平/隐式提纯/掺杂剂/催化剂等技巧
- [[开源项目分析/阅读/Harness工程-Multi-Agent架构实践|Harness Engineering]] — 数据研发 Multi-Agent Harness 工程实践，阿里技术团队
- [[开源项目分析/阅读/1688-Multi-Agent超级组织实践|1688 Multi-Agent 超级组织实践]] — 1688 数据中心 Multi-Agent 研发小队实录，KST 三层知识工程 + Harness/Loop Engineering + Squad 协作模式
- [[开源项目分析/阅读/Hermes-Kanban多Profile持久化工作流与SubAgent对比|Hermes Kanban vs SubAgent]] — Hermes Kanban 多 Profile 持久化工作流与 CC/OpenCode SubAgent 5 维对比
- [[开源项目分析/阅读/Medal-W-Key-前端基础设施现代化复盘|Medal W-Key 前端基础设施现代化]] — Medal.tv Electron+Web 前端 Macro→Micro 现代化路径，barrel file 与 tree-shaking 实战权衡
- [[开源项目分析/阅读/htmx-与AI协作的具体案例|htmx 与 AI 协作的具体案例]] — htmx 作者 Carson Gross 用 Claude 修 hyperscript parser bug 全过程，AI 调查/测试强、方案设计弱，技术债指数增长论
- [[开源项目分析/AI代码审查/Open-Code-Review-阿里AI代码审查工具|Open Code Review]] — 阿里 AI 代码审查 CLI 工具，确定性工程×Agent 混合驱动，10.5K Stars
- [[开源项目分析/依赖分析工具/dependency-cruiser-JS依赖分析和架构治理工具|dependency-cruiser]] — JS/TS 依赖分析与架构治理工具，可编程规则引擎，6,934 Stars
- [[开源项目分析/AI代码智能/CodeGraph-vs-GitNexus-vs-CodeReviewGraph-代码智能工具横向对比|CodeGraph vs GitNexus vs CRG]] — AI 代码智能工具三大明星横向对比，60K/44K/19K Stars
- [[开源项目分析/Agent协作工作台/Agent协作工作台赛道对比|Agent 协作工作台赛道对比]] — **四家全景**（Multica / Nimbalyst / claude-squad / n8n）跨两层对比：编码 agent 人机协作层 3 家 + 邻接的自动化层 n8n；含五个关键分歧点、**vibe-kanban 关停的赛道出清信号**、组合选型建议
- [[开源项目分析/Agent协作工作台/Multica-人机同编的Agent协作工作台|Multica — 人机同编的 Agent 协作工作台]] — 把编码 agent CLI 收编成看板上能领 issue 的同事，26 个 CLI 驱动，自托管免费无上限、Cloud 按人席位（agent 不占席位），source-available 授权，53.6K Stars
- [[开源项目分析/Agent协作工作台/Nimbalyst-本地优先的可视化Agent工作台|Nimbalyst — 本地优先的可视化 Agent 工作台]] — Electron + iOS 伴侣，人机共编同一批文件 + **文档级红绿 diff 审批**，Agent Harness 八层理念，纯 MIT，1.9K Stars
- [[开源项目分析/Agent协作工作台/claude-squad-终端多Agent并行管理器|claude-squad — 终端多 Agent 并行管理器]] — tmux + git worktree，一个终端并行跑 N 个 agent，5 分钟装完，AGPL-3.0，8.6K Stars（⚠️ 两个月停更）
- [[开源项目分析/Agent协作工作台/n8n-Agent自动化与工作流编排平台|n8n — Agent 自动化与工作流编排平台]] — 20.8 万 star 的 fair-code 工作流平台，1500+ 集成，Agents 已成一等构件（Preview），**不 spawn 编码 CLI 而编排 LLM loop**，按执行次数计费
- [[开源项目分析/AI编码工程化/Trellis-AI编码工程框架|Trellis — AI 编码工程框架]] — 跨平台 AI Coding Agent Harness，4 阶段循环 + spec 学习闭环 + 17 平台适配器，12.8K Stars
- [[开源项目分析/AI编码工程化/spec-kit-GitHub官方规范驱动开发|spec-kit — GitHub 官方规范驱动开发]] — GitHub 官方 Spec-Driven Development 工具集，122K Stars，MIT，含与 Trellis 详细对比
- [[开源项目分析/AI编码工程化/Superpowers-AI编码工程师方法论与Skills框架|Superpowers — AI 编码工程师方法论与 Skills 框架]] — obra/superpowers 13+ composable skills 自动触发，TDD/code review/verification 强约束，257K Stars，MIT
- [[开源项目分析/AI编码工程化/Ralph-Autonomous-AI-Coding-Loop|Ralph — Autonomous AI Coding Loop]] — snarktank/ralph 自主 AI 编码循环，PRD 拆小 story + 每轮 fresh context，21.2K Stars，MIT
- [[开源项目分析/AI编码工程化/ponytail-编码效率技能集与多Agent适配|ponytail — 编码效率技能集与多 Agent 适配]] — DietrichGebert/ponytail "lazy senior dev" 人格 + 7 层 ladder，自带 4-arm 公开 benchmark + 安全独立打分，97K Stars，MIT，适配 20+ agent
- [[开源项目分析/AI编码工程化/GitHub-Copilot-降本实践-任务质量优先|GitHub Copilot 降本实践]] — GitHub 官方四项降本改动（选择性压缩输出 / 移除行号 / 压缩提示词 / 后台结果直投），核心原则「以任务最终结果而非单次调用 token 数为优化目标」，附 RTK 局部压缩陷阱与提示词行为测试教训
- [[开源项目分析/AI编码工程化/Skill-Based-Architecture-项目级Skill编写方法论|SBA — 项目级 Skill 编写方法论]] — LINUX DO 长文《如何写一个好的 skill》+ WoJiSama/skill-based-architecture：薄壳路由 + SessionStart/PreToolUse 双 hook + AAR 任务闭环 + 2/3 录入门槛 + templates/smoke-test 兜底，580 Stars，MIT
- [[开源项目分析/阅读/OpenHands-MetaGPT-Hermes-Kanban对比|OpenHands / MetaGPT / Hermes Agent 的 Kanban 对比]] — 三家 AI Agent 框架任务管理横向对比，OpenHands 伪 kanban（TaskTrackerTool 三态清单）/ MetaGPT 无 kanban（SOP + 消息总线）/ Hermes 真 kanban（SQLite 9 态状态机）
- [[开源项目分析/阅读/WOFF-16年演进史与IFT未来方向|WOFF 16 年演进史与 IFT 未来方向]] — W3C 官方纪念 WOFF 1.0 公开草案 16 周年：Web 字体格式标准史（WOFF 1.0→2.0）、DRM 放弃、艾美奖、IFT 增量传输未来方向
- [[开源项目分析/阅读/MattPocock-AI时代软件基础四本书|Matt Pocock：AI 时代软件基础]] — AI Engineer Summit 演讲：Spec-to-Code 陷阱、经典理论映射、Grill Me 等五技巧、两种范式对比
- [[开源项目分析/阅读/Knowledge-Management-Dynamics-九章读后|知识管理不是建一个知识库]] — 论文集《Knowledge Management Dynamics》九章读后：把"知识管理"还原为七个转换过程（表示/连接/学习/传播/共享/迁移/行动），卡点诊断先于工具选型
- [[开源项目分析/阅读/PixVerse-R2-实时世界模型解读|PixVerse R2 — 实时世界模型解读]] — 爱诗科技 R2 技术报告解读：一个模型撑起空间/故事/角色三种玩法，Omni Causal AR 两段式训练收敛 + Dynamic Chunk + 多尺度记忆 + Error Bank + 实时加速三件套
- [[开源项目分析/阅读/learn-pstack|learn-pstack 阅读笔记]] — AI 自动化 = 目标 + 流程；信任与验证是 Agent 体系的基石，含监督 Agent 的四条做法
- [[开源项目分析/AI-Agent框架/Pydantic-AI-类型安全的Python-Agent框架|Pydantic AI — 类型安全的 Python Agent 框架]] — Pydantic 团队出品的 Python Agent 框架，V2 用 capability 单原语统一全部扩展点，全厂商适配 + 端到端类型安全，19,976 Stars，MIT，含官方 10 篇竞品对比页与 V2 破坏性升级踩坑清单
- [[开源项目分析/AI-Agent框架/dsh-superagent-DeepSeek官方GitHub仓库专属编码Agent|dsh-superagent — DeepSeek 官方 GitHub 仓库专属主动式编码 Agent]] — Source/Trigger/Eval/Mandate/Ticket 六概念授权模型，DSH plugin bundle 形态；11,268 Stars（发布 2 天），MIT，**仅 1 次提交的研究原型**；本机实测 **WSL 部署成功、Windows 37 个失败全是平台限制**（Linux 上 8 个平台文件全通过），含 1 个飞书事件消费 flaky test 的时序竞态根因分析；附一键部署脚本与三个踩坑清单
- [[开源项目分析/AI-Agent框架/HarnessPro-递归Harness自我改进框架|HarnessPro — 递归 Harness 自我改进框架]] — 清华 Z.AI 的 harness 双目标 Pareto 优化框架，142 Stars（API 实测），MIT，**仅 1 次提交且核心进化闭环未开源**（源码 grep：pareto/frontier 仅命中 README、test_synth 零命中），仓库只给九个冻结 harness 产物 + 评测框架；含可直接抄用的三阶段预算门控（Economy/Convergence/Finalize + PreToolUse deny）与任务自适应 effort 配方，以及 Codex TOML / Claude Code 两条 hook 接入路径
- [[开源项目分析/AI编码工程化/AI编码质量体系-六层判定结构与落地路径|AI 编码质量体系 — 六层判定结构与落地路径]] — 跨项目深度调研：代码九成由 AI 产出后的质量保证体系，DORA/METR 效率与稳定性证据 + 意图/规约/验证/审查/信任/边界**六层判定结构** + Meta RADAR 等 11 个热门项目机制对照 + 三阶段落地路径与四个常见误判，29 条来源
- [[开源项目分析/阅读/DeepSeek-Super-agent架构-双层事件驱动与存算分离|DeepSeek Super-agent 架构]] — DeepSeek 官方公开的常驻多任务 Agent 架构：双层（Router/Worker）、事件驱动（Trigger/Thread/订阅直通）、异步全双工（单次回复 ≤100 词）、存算分离（云端 Loop + 端侧 daemon/BYOM）、外部 Watchdog；含消融实验（Super-agent P50 12.4 分钟 vs 单 Session 29.5 分钟，直通省 37% 读缓存 token）与四类开放问题；附本机 dsh-superagent-prototype 源码逐条对照（六项对应、三项未实现）

- [[开源项目分析/阅读/Agent自动化系统四层架构-事件中台到飞书批奏折|Agent 自动化系统四层架构]] — 卡兹克个人版 Agent 自动化系统：事件中台（rules.json 声明式规则 + 统一格式 + 去重 + 内网反向长轮询接单）、模型按任务分工调度、自建 CI 五步（只读审查/隔离 VM 检查/门禁合并/发布/上线核实）、飞书卡片「批奏折」只保留六类必须人决策的事；**附本机 Hermes 源码逐条对照（12 项）与对原文数字主张的外部核验（实抓 GitHub API：stars 9,213 吻合，但「10 月近千 PR」实测仅 129、差约 7 倍）**
## 前端

- [[前端/CSS/CSS|CSS]]
- [[前端/CSS/Color|Color]]
- [[前端/CSS/Grid|Grid]]
- [[前端/CSS/Selector|Selector]]
- [[前端/CSS/常用的图片格式|常用的图片格式]]
- [[前端/HTML/HTML|HTML]]
- [[前端/HTML/meta|meta]]
- [[前端/Javascript/ArrayBuffer|ArrayBuffer]]
- [[前端/Javascript/Audio|Audio]]
- [[前端/Javascript/CJS, ESM, Webpack|CJS, ESM, Webpack]]
- [[前端/Javascript/Canvas|Canvas]]
- [[前端/Javascript/Document|Document]]
- [[前端/Javascript/Event|Event]]
- [[前端/Javascript/File System API|File System API]]
- [[前端/Javascript/Function|Function]]
- [[前端/Javascript/Import maps|Import maps]]
- [[前端/Javascript/JSON和Javascript|JSON和Javascript]]
- [[前端/Javascript/Javascript正则|Javascript正则]]
- [[前端/Javascript/Number/Bigint|Bigint]]
- [[前端/Javascript/Number/Javascript浮点数|Javascript浮点数]]
- [[前端/Javascript/Number/Number|Number]]
- [[前端/Javascript/Object/Array|Array]]
- [[前端/Javascript/Object/Javascript|Javascript]]
- [[前端/Javascript/Object/Javascript面向对象|Javascript面向对象]]
- [[前端/Javascript/Object/Javscript 属性和方法|Javscript 属性和方法]]
- [[前端/Javascript/Object/RegExp|RegExp]]
- [[前端/Javascript/Object/This|This]]
- [[前端/Javascript/Promise|Promise]]
- [[前端/Javascript/Reflect|Reflect]]
- [[前端/Javascript/Scheduler|Scheduler]]
- [[前端/Javascript/大文件上传|大文件上传]]
- [[前端/Javascript/如何处理循环引用|如何处理循环引用]]
- [[前端/Javascript/常见的问题及解决方案|常见的问题及解决方案]]
- [[前端/Javascript/作用域|作用域]]
- [[前端/Javascript/执行上下文|执行上下文]]
- [[前端/Javascript/解决ESM Import 过多|解决ESM Import 过多]]
- [[前端/React/API|API]]
- [[前端/React/FAQ|FAQ]]
- [[前端/React/Headless UI 和 React Hooks|Headless UI 和 React Hooks]] — Headless UI 和 React Hooks.md
- [[前端/React/Hooks|Hooks]]
- [[前端/React/React状态管理|React状态管理]]
- [[前端/React/React 事件|React 事件]]
- [[前端/React/React 的错误捕获|React 的错误捕获]]
- [[前端/React/Scheduler|Scheduler]]
- [[前端/React/Utils|Utils]]
- [[前端/React/为啥react没有keep-alive|为啥react没有keep-alive]]
- [[前端/Typescript/Typescript|Typescript]]
- [[前端/Typescript/tsconfig|tsconfig]]
- [[前端/Typescript/从d.ts了解typescript|从d.ts了解typescript]]
- [[前端/Typescript/类型|类型]]
- [[前端/Vue/Vue Router|Vue Router]]
- [[前端/Vue/响应式系统|响应式系统]]
- [[前端/Vue/组件|组件]]
- [[前端/动画/Lottie|Lottie 动画]]

## 跨平台开发

- [[跨平台/Electron/Electron 优化|Electron 优化]]
- [[跨平台/Electron/FAQ|FAQ]]
- [[跨平台/Electron/工具/工具|工具]]
- [[跨平台/Electron/工具/日志|日志]]
- [[跨平台/MiniProgram/概览|概览]]
- [[跨平台/RN/ADB|ADB]]
- [[跨平台/RN/三方库|三方库]]
- [[跨平台/RN/事件|事件]]
- [[跨平台/RN/优化|优化]]
- [[跨平台/RN/样式|样式]]
- [[跨平台/RN/模块|模块]]
- [[跨平台/RN/组件|组件]]
- [[跨平台/RN/踩坑|踩坑]]
- [[跨平台/RN/配置|配置]]
- [[跨平台/网页唤醒本地程序|网页唤醒本地程序]]

## 音视频

- [[音视频/流媒体/直播流|直播流]]
- [[音视频/视频/视频|视频]]

## 资源（PARA Resources）

- [[20-资源/AI-工具|AI 工具]] — AI 时代工具索引
- [[20-资源/前端工具|前端工具]] — 前端开发工具索引
- [[20-资源/命令行工具|命令行工具]] — 终端工具索引

## 归档（PARA Archive）

- [[30-归档/README|归档规则]] — 何时把笔记移到归档

## 根目录文件

- [[Home|知识库]] — 明的知识库
- [[index|Repository]] — Welcome to knowledge base.
