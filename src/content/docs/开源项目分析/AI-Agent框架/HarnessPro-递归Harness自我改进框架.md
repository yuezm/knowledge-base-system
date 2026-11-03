---
title: HarnessPro - 递归 Harness 自我改进框架
description: 清华 Z.AI 团队的 harness 优化框架，用双目标 Pareto 优化把 agent harness 进化成 Lite/Medium/Heavy 三档；论文方法已发表但核心进化闭环未开源，仓库只给冻结后的九个 harness 产物与评测框架
status: active
tags: [ai, ai-agent, coding-agent, agent-harness, cost-optimization, self-improvement, prompt-engineering]
related:
  - "[[开源项目分析/AI编码工程化/GitHub-Copilot-降本实践-任务质量优先]]"
  - "[[开源项目分析/AI-Agent框架/Pydantic-AI-类型安全的Python-Agent框架]]"
  - "[[开源项目分析/AI编码工程化/Ralph-Autonomous-AI-Coding-Loop]]"
  - "[[开源项目分析/AI编码工程化/Trellis-AI编码工程框架]]"
---

# HarnessPro - 递归 Harness 自我改进框架

> 仓库：https://github.com/pzs19/HarnessPro
> 论文：arXiv 2610.26770 v2（2026-10-20，41 页，under review）
> 项目页：https://pzs19.github.io/HarnessPro/
> 前作 RHO：https://github.com/wbopan/retro-harness（arXiv 2606.05922）
> 采集时间：2026-11-03（数据来自 GitHub API 实测 + 源码 grep 复核 + WSL 下 hook 脱机自测）

## 一句话结论

**论文方法已发表，但核心进化闭环未开源**：仓库只提供九个**冻结后**的 harness 产物（Lite/Medium/Heavy × 三个 benchmark）和一套评测框架，README 宣称的"递归自我改进闭环"在源码中零命中。真正能直接用的是那套 harness 配置本身。

---

## 硬数据

| 维度 | 实测值 |
| --- | --- |
| 创建时间 | 2026-09-24 |
| 最后 push | 2026-10-28 |
| Commit 数 | **1**（"Initial release"，2026-10-19） |
| Stars / Forks | 142 / 18 |
| Watchers | 0 |
| Open issues | 1（HuggingFace Papers with Code 验证请求） |
| Releases / Tags | **0 / 0** |
| License | MIT |
| 主语言 | Python |
| 仓库体积 | 9.8 MB（解压 49 MB，`third_party/` 独占 47 MB） |
| 分支 | `main` + `gh-pages` |

> **注意**：GitHub 页面快照常滞后（本项目快照显示 128 stars，API 实测 142）。一律以 API 为准。

**提交节奏异常**：只有 1 个 commit，但 `pushed_at`（10-28）比 commit 日期（10-19）晚 9 天——期间有 force-push 或分支操作，无增量历史可追溯。

---

## 核心创新：把 harness 进化做成双目标 Pareto 优化

**Agent harness** = 管理模型与环境交互的软件层：提示词、工具与 skills、上下文与记忆机制、hooks、验证策略。

HarnessPro 的优化目标：

```
min_h  (−PR(h), C(h))    s.t.  PR(h) ≥ PR(h₀)
```

即在**保持通过率不低于初始 harness** 的前提下压低执行成本。输出不是单一 harness，而是沿 Pareto 前沿的**三个工作点**：

- **Lite** — 成本优先（省预算）
- **Medium** — 平衡
- **Heavy** — 性能优先

### 论文 Table 1 的定位（唯一性所在）

| 方法 | 目标 | 反馈 | 迭代 | 输出 |
| --- | --- | --- | --- | --- |
| AFlow | Pass | ground truth | 递归 | 单一 |
| SkillMOO | Pass + Cost | ground truth | 递归 | Pareto 集 |
| RHO | Pass | label-free | 单轮 | 单一 |
| AHE | Pass | ground truth | 递归 | 单一 |
| **HarnessPro** | **Pass + Cost** | **label-free** | **递归** | **Pareto 集** |

**在「双目标 + 标签自由 + 递归」三者同时满足的格子里它是唯一的。**

---

## 开源了什么 / 没开源什么

### ✅ 开源（可立即使用）

1. **九个冻结 harness** — `harnesses/{terminal-bench-2,swe-bench-pro,programbench}/{lite,medium,heavy}/`
   - `runtime/policy.json`（运行时策略）、`runtime/hook.py`（预算门控）、`runtime/model_instructions.md`（指令）
   - SWE-bench Pro 档位额外含 `bin/repair-verify`、`checklists/contract-verification.md`、`runtime/profile_rubric.md`
2. **完整评测框架** — `src/rho/`（20,688 行）+ 三个 runner（`run_tb2_harness_eval.py` 134KB、`run_swebench_pro_harness_eval.py` 164KB、`run_programbench_eval.py` 72KB）
3. **Agent 适配层** — Codex CLI、Claude Code（hook adapter）、Anthropic Messages、Responses API、fake agent
4. **成本核算** — `src/rho/pricing.py`，区分 uncached input / cached input / output 三档计价
5. **离线回归测试** — `uv run python -B -m unittest discover -s tests -v`

### ❌ 没开源（论文核心）

源码全量 grep（排除 `third_party/`）：

| 关键词 | 命中 | 说明 |
| --- | --- | --- |
| `pareto` / `Pareto` | **1**（仅 README.md） | 无实现代码 |
| `frontier` | **1**（仅 README.md） | 无实现代码 |
| `test_synth` / `TestSynth` | **0** | 测试合成器完全缺失 |
| `weighted_squared` | **0** | 选择准则无实现 |
| `evolution` / `evolve` | 3（README + docs + 一条注释） | 全是散文提及 |
| `diagnos` | 13 | 均为**下游消费**（observability / grader / patching），非诊断生成器 |

论文 Algorithm 1 的五个组件 —— 轨迹分析器 `Analyzer`、进化规划器 `Plan`、harness 编辑器 `Edit`、测试合成器 `TestSynth`、Pareto 过滤与归一化加权平方距离选择 —— **一个都没开源**。

论文自己也承认：`docs/evaluation.md` 写明 "GLM-5.2 evolved harness snapshots **are not included** in this release"。

> **想复现论文方法，必须自己实现这五步。** 仓库给的是答案（产物），不是过程（生产线）。

---

## 三条核心机制（源码坐实）

### 1. 任务自适应路由

`policy.json` 的 `classifier` 段：

```json
"classifier": {
  "type": "model", "model": "gpt-5.5", "reasoning_effort": "medium",
  "transport": "responses", "fallback_profile": "standard",
  "rubric_file": "profile_rubric.md", "timeout_s": 120, "max_attempts": 3
}
```

每次任务先用模型读 `task/prompt.md`，按 rubric 从 5 档中选一档（compact/lean/standard/deep/research），该档决定 reasoning effort 与工具预算。

**源码位置**：
- `src/rho/harness_runtime.py:54` — `class ModelClassifierConfig`
- `src/rho/harness_runtime.py:273` — 校验 transport ∈ {anthropic, codex, responses}
- `src/rho/harness_runtime.py:282-287` — 强制 `rubric_file` 存在且位于 `runtime/` 内

**坑**：`docs/claude-code.md` 明确警告——把 solver 换成 Claude Code **不会**切换分类器的 transport/model/rubric。GPT-5.5 策略仍需 `CODEX_CONFIG`，否则分类器走不通。

### 2. 分阶段预算门控

`hook.py` 在 `PreToolUse` 事件计数，按档位注入阶段提醒，超预算直接 `deny`：

```python
# harnesses/terminal-bench-2/medium/runtime/hook.py:71-90
finalize = int(selection.get("finalize_after_tools") or 0)
if finalize and count > finalize:
    print(json.dumps({"hookSpecificOutput": {
        "hookEventName": "PreToolUse",
        "permissionDecision": "deny",
        "permissionDecisionReason": ("The task tool budget is exhausted. ...")}}))
```

三阶段语义：
- **Economy**（`economy_after_tools`）：批量独立检查、抑制过程叙述、不重复无变更检查
- **Convergence**（`strict_after_tools`）：停止广谱探索，只查与当前失败/交付物直接相关的证据
- **Finalize**（`finalize_after_tools`）：停止增加语义范围，只做实现收尾 + 干净构建 + 聚焦校验

**关键设计**：提醒通过 `additionalContext` 追加到**工具结果尾部**，而非注入 prompt 前缀——保住 prompt cache（论文 §5.3 明确这是成本优化手段之一）。

### 3. 工具输出压缩（RTK）

`tool_output` 段：`history_token_limit` / `max_chars` / `head_chars` / `tail_chars` / `rtk_enabled`。

**源码位置**：`src/rho/harness_runtime.py:831`（读 `rtk_enabled`）、`:1156-1165`（通过 `RHO_RTK_BIN` 注入第三方 RTK 二进制，捆绑版本 0.28.2，仅 Linux x86-64）。

### 三档差异实测

关键：**tb2 三档的 `hook.py` 逐字节相同**（md5 一致，lite 仅多 1 个空行），**ProgramBench 的 medium 与 heavy 的 `policy.json` 完全相同**。差异几乎全在 profile 阈值与 reasoning effort。

**Terminal-Bench 2（standard 档）**

| 档位 | reasoning_effort | economy | strict | finalize |
| --- | --- | --- | --- | --- |
| Lite | medium | 14 | 26 | **38** |
| Medium | medium | 14 | 26 | **44** |
| Heavy | **high** | 18 | 38 | **60** |

**SWE-bench Pro（standard 档）**

| 档位 | reasoning_effort | economy | strict | finalize | history_token_limit |
| --- | --- | --- | --- | --- | --- |
| Lite | medium | 12 | 26 | 40 | 900 |
| Medium | medium | 20 | 42 | 64 | **1400** |
| Heavy | **high** | 28 | 56 | **84** | 1400 |

**ProgramBench**（无分类器，固定 profile）

| 档位 | default_profile | effort | economy | strict | finalize | rtk |
| --- | --- | --- | --- | --- | --- | --- |
| Lite | balanced | high | 28 | 48 | 56 | false |
| Medium | heavy | high | 36 | 60 | 76 | false |
| Heavy | heavy | high | 36 | 60 | 76 | false |

> **ProgramBench 的 medium 与 heavy 运行时配置完全一致**，差异仅在 `model_instructions.md` 多一段 "Semantic evidence checkpoint"（要求为每个行为族找到端到端路径，而不只是"接受了调用"）。论文 Table 2 里两者确有差异（67.9% vs 69.6%），但差异**全部来自那几十行自然语言指令**。这个 benchmark 上的"heavy"提升近乎纯提示词工程。

---

## 论文核心结果（Table 2，GPT-5.5 × Codex）

| 方法 | TB2 通过率 | TB2 成本 | SWE-Pro 通过率 | SWE-Pro 成本 | ProgBench 通过率 | ProgBench 成本 |
| --- | --- | --- | --- | --- | --- | --- |
| Vanilla | 69.5 | $0.89 | 59.0 | $1.88 | 60.3 | $2.65 |
| RHO（前作） | 76.3 | $1.09 | 80.0 | $2.68 | 68.8 | $3.59 |
| Balance（RHO 变体） | 74.6 | $0.79 | 78.0 | $2.08 | 65.7 | $3.29 |
| RHO+Iteration | 76.3 | $0.82 | 80.0 | $1.90 | 68.3 | $3.13 |
| **HarnessPro-Lite** | 72.9±1.7 | **$0.43** | 72.3±0.6 | **$0.80** | 64.3±0.04 | **$2.18** |
| **HarnessPro-Medium** | 76.3±1.7 | $0.56 | 79.0±1.0 | $1.26 | 67.9±0.47 | $2.90 |
| **HarnessPro-Heavy** | **80.8±1.0** | $0.72 | **80.7±0.6** | $1.97 | **69.6±1.03** | $2.95 |

**相对 RHO 净收益**（三 benchmark 平均）：**+2.0pp 通过率 / −26.1% 成本**。TB2 上 Heavy 是 **+4.5pp / −33.9%**。

**消融（Table 3）**
- 去掉 test synthesizer → 通过率掉 **3.4–10.0pp**（影响最大的一环）
- 去掉 planner → SWE-Pro Medium 从 79.0% → 73.0%
- 把 HarnessPro 的动态路由 / 预算 hook 直接移植给 RHO → 成本降但**性能也降**，均被 HarnessPro 支配 → 收益来自**协同**而非单一机制

**论文自述的关键否证**（§5.3）：HarnessPro **并非**靠"压缩上下文"或"提高 reasoning effort"取胜。消融显示 uniform low reasoning effort 会让 SWE-Pro 通过率从 80.0% 崩到 59.0%。收益来自**按任务动态分配** effort 与预算。

---

## 怎么实践：三条路径（按成本从低到高）

### 路径 A：只抄配置（推荐，零依赖）

**适用**：自建 coding agent，想立刻拿到「分阶段预算门控 + 任务自适应 effort + 工具输出压缩」的成熟配方。

从 `harnesses/*/runtime/` 抄三样东西（MIT，逐行可读，与论文消融结论直接对应）：

1. **`policy.json` 的 profile 阈值表** — 五档 effort + 三阶段预算数值
2. **`hook.py` 的三阶段门控逻辑** — `PreToolUse` 计数 + `additionalContext` 注入 + 超限 `deny`
3. **`model_instructions.md` 的措辞** — Economy / Convergence / Finalize 三阶段语义如何写进指令

**接法**：
- **Codex CLI** — `src/rho/harness_runtime.py:1188-1215` 就是现成模板，生成 TOML：
  ```toml
  [[hooks.SessionStart]]
  matcher = "^startup$"
  [[hooks.SessionStart.hooks]]
  type = "command"
  command = { /* RTK_TELEMETRY_DISABLED=1 RHO_RUNTIME_STATE_ROOT=... python3 hook.py */ }
  timeout = 10
  additionalContextLimit = 1200

  [[hooks.PreToolUse]]
  [[hooks.PreToolUse.hooks]]
  type = "command"
  command = { /* 同上 */ }
  timeout = 10
  additionalContextLimit = 1200

  [[hooks.PostToolUse]]
  [[hooks.PostToolUse.hooks]]
  type = "command"
  command = { /* 同上 */ }
  timeout = 10
  additionalContextLimit = 1800
  ```
- **Claude Code** — `src/rho/agent/claude_code_hook_adapter.py` 是适配层：读 stdin 的 Claude Code hook 协议，规范化后转发给同一个核心 hook（`RHO_CLAUDE_CORE_HOOK` 环境变量指定核心 hook 路径）

**hook.py 的两个输入契约**（`harness_runtime.py:1130` 附近）：
- `RHO_RUNTIME_SELECTION_PATH` — 指向 selection JSON（含各 profile 的阈值）
- `RHO_RUNTIME_STATE_ROOT` — 工具计数状态目录（用 `fcntl.flock` 加锁，防并发写竞态）

> ⚠️ **`fcntl` 是 POSIX-only**。hook.py 在原生 Windows 上会 `ImportError`。Windows 走 WSL，或改用 Claude Code settings.json 的 hook 机制（Windows 版 Claude Code 用 PowerShell/WSL 执行）。

### ✅ 本机实测（2026-11-03，WSL Ubuntu，hook 脱机自测）

`hook.py` 是 **stdlib-only**，可脱离 Docker / 基准数据 / 模型调用单独跑。实测结果：

| 阶段 | 触发点 | 行为 |
| --- | --- | --- |
| SessionStart | 启动时 | 回传 `session_context` 到 `additionalContext` |
| Economy | **第 14 次**工具调用 | 注入"批量检查、抑制叙述、不重复无变更检查"提醒 |
| Convergence | **第 26 / 34 / 42 次** | 注入"停止广谱探索，只查与当前失败直接相关的证据"提醒（间隔 = `strict_reminder_every=8`） |
| **Deny** | **第 45 次** | `permissionDecision: deny`，工具调用被**硬拦截**，返回 "The task tool budget is exhausted" |

即：**三阶段门控不是纸面设计，是真实运行的行为**。复现方式：

```bash
# 构造 selection.json（从 policy.json 的 profiles.standard 抄阈值）
export RHO_RUNTIME_SELECTION_PATH=$W/selection.json
export RHO_RUNTIME_STATE_ROOT=$W/state
HOOK=harnesses/terminal-bench-2/medium/runtime/hook.py

# 逐次喂 PreToolUse 事件，观察阶段切换与 deny
for i in $(seq 1 60); do
  echo '{"hook_event_name":"PreToolUse","cwd":"'$W'","tool_name":"Bash","tool_input":{"command":"ls"}}' \
    | python3 $HOOK | grep -oE 'Economy|Convergence|deny' && echo "  #$i"
done
```

⚠️ **原生 Windows 跑不了**：`hook.py` 第 11 行 `import fcntl`，原生 Windows Python 直接 `ModuleNotFoundError: No module named 'fcntl'`（已实测）。必须走 **WSL** 或任何 POSIX 环境。

### 路径 B：跑完整评测（需 Linux）

**前置**：Linux、Python 3.12/3.13、uv、Docker + Compose、Codex CLI 0.147.0。

```bash
git clone https://github.com/pzs19/HarnessPro.git && cd HarnessPro
uv sync --frozen
uv run python scripts/prepare_runtime.py   # 恢复捆绑工具的可执行权限
```

然后按 `docs/evaluation.md` 配 `CODEX_CONFIG` / `CODEX_BIN` / 基准数据，跑三个 runner 之一。

**先用 `--max-tasks 1` 做单任务冒烟测试**，别一上来跑全量。

**离线回归检查**（不需要容器、不调模型）：
```bash
uv run python -B -m unittest discover -s tests -v
```

### 路径 C：真正跑自我进化闭环（需自己实现）

这是**论文方法本身**，仓库没给代码。你需要自己实现五步：

1. **轨迹分析器** — 从多次 rollout 中诊断失败模式、冗余工具调用、可避免计算
2. **进化规划器** — 三条指令（成本优先 / 平衡 / 性能优先）生成改进计划
3. **harness 编辑器** — 在独立 workspace 里实施计划并 commit（保证可追溯可回滚）
4. **测试合成器** — 从任务描述 + 初始轨迹生成固定测试（论文证明这比 LLM judge 的失败召回高 41.7pp：41.7% → 83.3%）
5. **Pareto 选择** — 过滤低于性能下限或被支配的候选，用归一化加权平方距离（Eq. 9）选 lite/medium/heavy 三个代表

**替代方案**：前作 **RHO**（`wbopan/retro-harness`）的闭环**是开源且能跑的**，且提供两条一行命令：
- Claude Code 用户：粘贴 `https://raw.githubusercontent.com/wbopan/retro-harness/main/.claude/workflows/retrospection.js` 作为 prompt
- Codex 用户：`curl -fsSLO https://raw.githubusercontent.com/wbopan/retro-harness/main/codex/retrospection.py && python3 retrospection.py`

RHO 在**自己已有的项目**上跑，不需 Docker/基准数据。它是单目标（仅性能）的 HarnessPro 前身，但闭环完整。

---

## 风险与坑

| 风险 | 等级 | 说明 |
| --- | --- | --- |
| **闭环未开源** | 🔴 高 | 论文核心五个组件全缺。想复现"方法"必须自己实现 |
| **单 commit / 0 release** | 🟡 中 | 无版本历史、无 tag、无 changelog。产物会随 force-push 静默变化，`uv.lock --frozen` 也锁不住 harness 内容 |
| **强环境绑定** | 🟡 中 | Linux + Docker + Codex CLI 0.147.0 + RTK 仅捆绑 Linux x86-64。Windows/macOS 需自备 `--rtk-binary` |
| **GLM-5.2 结果不可复现** | 🟡 中 | docs 明确说 GLM 快照未包含。论文另一半实验数据无法在本仓库复现 |
| **分类器与 solver 解耦** | 🟡 中 | 换 solver 不会换分类器。GPT-5.5 策略 + Claude Code solver 会残留 `CODEX_CONFIG` 依赖 |
| **ProgramBench heavy 增益近乎纯提示词** | 🟢 低 | medium/heavy 的 policy.json 完全相同，差异只有几十行指令。别期待运行时机制上的区别 |
| **数据/镜像需自备** | 🟢 低 | 基准数据、grader 镜像、API 凭据均不附带 |
| **hook.py 的 fcntl** | 🟢 低 | POSIX-only，原生 Windows 不可用，需 WSL |

---

## 横向对比

| 对比项 | **HarnessPro** | **RHO (retro-harness)** | **HarnessX** | **HarnessFix** | **walkinglabs/learn-harness-engineering** |
| --- | --- | --- | --- | --- | --- |
| ⭐ Stars | 142 | 68 | 506 | 26 | **23,027** |
| 仓库年龄 | 2026-09-24（41 天） | 2026-06-07 | 2026-04-30 | 2026-06-22 | 2026-03-29 |
| 最后 push | 2026-10-28 | 2026-10-30 | 2026-11-03 | 2026-07-02 | 2026-10-22 |
| License | MIT | MIT | — | — | — |
| 优化对象 | 完整 harness | skills + tools | harness 原语组合 | harness 修复 | 工程方法论 |
| 双目标（性能+成本） | ✅ **唯一** | ❌ | ❌ | ❌ | ❌ |
| 标签自由 | ✅ | ✅ | ❌ | ❌ | ❌ |
| **闭环代码开源** | ❌ **仅产物** | ✅ `rho evolve` 可跑 | ✅ | ✅ | — |
| 输出形态 | 三档 Pareto 集 | 单一 harness | 可组合 harness | 修复补丁 | 教程/规范 |
| 上手难度 | **高** | **低** | 中 | 中 | 低 |

**关键洞察**
1. **RHO 才是真正"能跑闭环"的** —— 一行命令贴进现有项目，不需 Docker/基准数据。HarnessPro 前置条件严苛得多。
2. **HarnessPro 的差异化不在"能不能优化"，而在"优化时把成本当第二目标"** —— 在"双目标 + 标签自由 + 递归"三者同时满足的格子里它是唯一的。
3. **`walkinglabs/learn-harness-engineering` 才是赛道流量入口** —— 23k stars，是 HarnessPro 的 162 倍，早 6 个月。方法论/教程类，不是工具框架。
4. **HarnessX 值得单独关注** —— 506 stars，比 HarnessPro 高 3.6 倍，2026-11-03 还在推。做"可组合、可适配、可演化的 harness 工厂"，走架构化路线且闭环已开源。

---

## 选型建议

- ✅ **选 HarnessPro 当**：跑三个 benchmark 想直接拿验证过的 harness 压成本 / 自建 coding agent 需要成熟的预算门控配方 / 关心成本-性能 Pareto 前沿这个方法论
- ✅ **选 RHO 当**：想**真的跑通**闭环且在**自己现有项目**上跑 / 一行命令上手
- ✅ **选 HarnessX 当**：要"可组合的 harness 架构"而非"现成产物"，且希望闭环开源
- ✅ **别选 HarnessPro 当**：复现论文方法的载体 / 跟踪上游演化的工具

**对自建 agent 栈的具体建议**：直接抄 `harnesses/*/runtime/` 里的三样东西 —— `policy.json` 的 profile 阈值表、`hook.py` 的三阶段门控逻辑、`model_instructions.md` 的措辞。MIT 许可、逐行可读、与论文消融结论直接对应。**不要**试图从它学"如何自动进化 harness" —— 那部分代码不存在。

---

## 与 GitHub Copilot 降本实践的关系

两者都指向同一个结论：**局部省 token 不等于全局省钱**。

Copilot 那篇的核心发现是"简洁但缺信息的工具响应反而会引发额外调用或重复劳动，让任务更慢更贵"，优化目标应是**最终任务结果**而非单次调用 token 数。

HarnessPro 的机制是同一洞察的工程化：
- **工具输出压缩**（RTK + head/tail 截断）解决"上下文膨胀"
- **分阶段预算门控**解决"无效探索"（Economy 阶段强制批量检查、Convergence 阶段禁止广谱探索）
- **任务自适应 effort**解决"用高 effort 做简单任务"

而 HarnessPro 论文 §5.3 的消融**反过来验证了 Copilot 的核心论点**：uniform low effort 让 SWE-Pro 通过率从 80.0% 崩到 59.0% —— 一味压缩必然反噬，必须按任务动态分配。

另外，HarnessPro 的 hook 把提醒追加到**工具结果尾部**而非 prompt 前缀，这正是为了保住 prompt cache —— 与 Copilot 那篇"减少取回往返轮次"的思路同源。

---

## 证据边界

- **未在本机实跑**任何评测（本机为 Windows，仓库要求 Linux + Docker + Codex CLI + 三套基准数据）
- ✅ **已实测** hook.py 三阶段门控（WSL Ubuntu，脱机自测，见「路径 A」）—— Economy@14 / Convergence@26,34,42 / Deny@45 均符合 policy.json 阈值
- **未实跑** `uv run python -m unittest discover -s tests`
- 论文数据全部来自 arXiv 全文（Table 2/3、§4、§5），**未经独立复现**
- 竞品 star 数与状态为 2026-11-03 API 实测；已对 RHO / claude-code / hermes-agent 做 README 停更横幅扫描，均未命中
- `src/rho/` 中 harness 相关实现已通过 grep 定位到具体行号，但未逐行通读全部 20,688 行
- "ProgramBench medium/heavy 差异仅在提示词"这一判断基于 policy.json 逐字节相同 + model_instructions.md diff，**未通过实际跑分验证因果**

---

## 参考

- [[开源项目分析/AI编码工程化/GitHub-Copilot-降本实践-任务质量优先]] — 同为"以任务最终结果而非单次调用 token 数为优化目标"，HarnessPro 是其工程化版本
- [[开源项目分析/AI-Agent框架/Pydantic-AI-类型安全的Python-Agent框架]] — 同为 Agent 框架层，类型安全路线 vs harness 优化路线
- [[开源项目分析/AI编码工程化/Ralph-Autonomous-AI-Coding-Loop]] — 自动循环范式，与 HarnessPro 的递归进化闭环对照
- [[开源项目分析/AI编码工程化/Trellis-AI编码工程框架]] — 上下文工程路线的对照方案
