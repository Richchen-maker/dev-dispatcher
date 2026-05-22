# dev-dispatcher 用户操作指南

> 给**人**看的说明书，不是给 LLM 看的契约。
> 契约见同目录 `SKILL.md` + `references/`。

---

## 0. 这是什么 / 我为什么需要它

**一句话**：你描述一个开发任务，dispatcher 帮你判断"这任务多重要 + 该走啥流程 + 该叫哪几个 skill"。

**类比**：项目经理。你说"加个归档功能"，PM 会问"是不是改 schema / 跨不跨用户 / 上不上生产"，然后告诉你"这是 L3 复杂度，要先 grill 需求、写契约测试、过双 review"。dispatcher 是 LLM 版的这位 PM。

**为什么需要**：

- 不想每次新需求都从零想"该用 TDD 吗 / 该写 ADR 吗 / 该 grill 吗"
- 想避免 L0 小改用 L4 重流程（过度工程）或 L4 重活用 L0 简流程（裸奔上线）
- 想在不同项目里**复用同一套质量判断**，不靠经验拍脑袋

---

## 1. 5 分钟首次体验

### Step 1 · 确认装好了

按你使用的 agent runtime 选择安装目录：

```bash
# Claude Code
ls ~/.claude/skills/dev-dispatcher/

# OpenClaw
ls ~/.openclaw/workspace/skills/dev-dispatcher/

# Codex
ls "${CODEX_HOME:-$HOME/.codex}/skills/dev-dispatcher/"
```

应该看到：`SKILL.md` `USER-GUIDE.md`（本文件）`references/` `tests/`。如果没有 → 这个 skill 没装。

在 Claude Code / OpenClaw / Codex 里说：

> "dev-dispatcher 这个 skill 装了吗？"

agent 会查并告诉你。

### Step 2 · 第一次跑（实战例子）

**cd 到你的任意一个真实项目**（**不是**文档工作区 / 空目录）：

```bash
cd ~/your-real-project   # 替换为你自己的项目路径
# 启动 Claude Code / OpenClaw / Codex 任一 agent runtime
```

然后**对 agent 说**（关键词触发，不用记命令）：

> 我要在用户表加 last_login_at 字段记录最后登录时间，前端不展示，**这个任务该怎么搞**？

dispatcher 会：

1. **自动跑 Bash 探测**你的项目（ls / find migrations / git log...）
2. **问你 1-3 个关键问题**（如"是否要迁移历史用户的字段？"）
3. **给你结构化输出**：等级 + 评分 + 该调用哪些 skill + 各步骤的门禁

### Step 3 · 你看到的输出长这样

```markdown
# Dispatch · 用户表加 last_login_at 字段

## 扫描结果（Phase 0）
ls: web 项目（next.js + prisma）| DB: prisma/schema.prisma | e2e: tests/e2e/ | override: 无
推断项目类型: web-app

## 反问记录
1. Q: 是否要迁移历史用户的字段（NULL vs 默认值）? → A: 默认 NULL，新登录写入

## 评分明细
| 维 | 分 | 证据来源 | 依据 |
|---|---|---|---|
| D1 影响范围 | 2 | 关键词 | 用户表跨 schema + backend，前端不动 |
| D2 跨端联动 | 1 | 反问 | 前端不展示，纯后端 |
| D3 数据状态 | 3 | 关键词 | 加字段 = schema 改但无历史迁移 |
| D4 权限/安全 | 1 | 默认 | 本用户写自己时间戳 |
| D5 失败代价 | 2 | 默认 | 字段错可加 default 修复 |

**L = max = 3** · **置信度: medium**

## 最近判例
- #4 用户表 billing_status migration (L1 距离=3) — 部分参考，看 DB 改动门禁

## 触发门禁
✅#1 单一事实源 · ✅#2 先 AC · ✅#3 grill-with-docs (D3≥3) · ✅#4 TDD · ⬜#5 · ✅#6 e2e · ✅#7 review · ✅#8 不准猜 · ✅#9 dry-run · ✅#10 验收

## 推荐调用序列
1. trellis:create-task — scope: schema + backend write
2. matt:grill-with-docs — 锁字段默认值 / 时区 / NULL 语义
3. superpowers:writing-plans — 拆 phase 1 schema + phase 2 backend
4. superpowers:test-driven-development — 写入/读出测试
5. migration dry-run on staging
6. superpowers:requesting-code-review — 一次独立 review
7. 人工验收（AC + 迁移日志）

## Fallback
若改成"包含跨用户管理员可查看其它用户登录时间" → D4 升至 3，门禁 #9 强化 rollback
```

### Step 4 · 你应该做什么

**dispatcher 给的是清单，不是执行**。它告诉你"该用哪些 skill"，**你**或当前 agent 主动调用每一步。

- 顺次跑推荐序列里的 step 1-7
- 每步用对应 skill 时再对 agent 说"用 matt:grill-with-docs 帮我..."（**显式触发那个 skill**）
- 跑到 step 6 review 通过、step 7 人工验收 OK → 任务完成

---

## 2. 何时该叫它（4 种典型场景）

| 场景 | 例句 | 期望输出 |
|---|---|---|
| **接到新需求** | "我要加个 X 功能，**这任务该怎么搞**" | L 等级 + skill 序列 + 门禁 |
| **评估 PR 复杂度** | "这个 PR 改了 Y 个文件 + auth 逻辑，**该走 L 几**" | L 等级 + 风险维度高亮 + review 建议 |
| **项目入门** | "我刚接手这个项目，**该装啥工具链**" | 项目类型推断 + 推荐 Trellis/Matt/Superpowers 初始化 |
| **开发卡住** | "X 这块卡住了，**该用什么 skill 帮我**" | 路由到 grill-me / systematic-debugging / writing-plans |

**关键词触发**任一即可（不用记完整短语）：

- "这任务怎么搞 / 该用哪几个 skill / 推荐开发流程 / 任务复杂度 / 该走 L 几 / 怎么开工 / 任务等级"
- 显式命令：`/dispatch <你的任务描述>`

---

## 3. 读懂 dispatcher 输出（每段什么意思）

### 3.1 评分明细 5 维表

dispatcher 给每个任务打 5 个 0-4 分：

| 维 | 通俗版 | 0 是什么 | 4 是什么 |
|---|---|---|---|
| **D1 影响范围** | 改多大 | 改文档 / 改注释 | 架构层改造 |
| **D2 跨端联动** | 几端要改 | 只改文档 | 多服务联动（队列/外部） |
| **D3 数据状态** | 数据有多敏感 | 不写 | schema 改 + 迁移历史 / 支付 |
| **D4 权限/安全** | 涉不涉鉴权 | 无 | 鉴权架构改造 / 安全敏感 |
| **D5 失败代价** | 出错多严重 | dev 瞬回 | 全量生产 / 不可逆 |

**最终 L = max(D1..D5)**——任一维度高就拉整体高。"D3=4 的 schema 改" 即使 D1=2 多文件，也算 L4。

### 3.2 触发门禁（10 条 Quality Contract）

按 L 等级 + 维度触发的强制要求：

| # | 门禁 | 何时 ✅ |
|---|---|---|
| 1 单一事实源 | 全部任务都立（用 Trellis 记录） |
| 2 先 AC 后代码 | L1+ |
| 3 跨模块/DB/权限 → grill-with-docs | L2+ 且对应维度 ≥ 3 |
| 4 TDD/characterization | L1+ 且涉及业务规则 |
| 5 contract test 前置 | D2 前后端同步 ≥ 3 |
| 6 e2e smoke / 发布前 full e2e | L3+ |
| 7 review 分级 | L2+ 一次；L4 双 review |
| 8 失败不准猜 | 全部 |
| 9 rollback / dry-run | L3+ 且 D3/D4 ≥ 3 |
| 10 人工验收看 AC | L1+ |

✅ 的是**必做**；⬜ 的是按风险**可省**。

### 3.3 推荐调用序列

**dispatcher 不替你跑这些 skill**——它只列。你或当前 agent 主动调。每个 skill 在主对话里**显式说出来触发**：

- "用 matt:grill-with-docs 帮我锁需求"
- "用 superpowers:writing-plans 出实施计划"
- "用 superpowers:test-driven-development 加测试"
- ...

### 3.4 Fallback 段（看清楚！）

dispatcher 写"若实际是 X 情况 → 升至 L(N+1)，要补 Y"——意思是"你给我的信息不全，如果真实情况是 X，你需要做更重的流程"。**置信度 < high 时必看这段**。

---

## 4. 何时**不**该叫它

| 场景 | 原因 |
|---|---|
| **L0 改文案 / 改注释** | dispatcher 调用本身耗时 ~1 分钟，比改 README 还慢 |
| **你已经明确知道该用哪几个 skill** | 直接调那些 skill，跳过 dispatcher 这层 |
| **紧急 hotfix（生产 down）** | 不在评估时间——直接 `superpowers:systematic-debugging` |
| **TRIVIAL 任务**（一行 fix / 改 lint 配置） | 仪式开销 > 任务本身 |

CLAUDE.md §〇 任务分级里 TRIVIAL 的不走 dispatcher。SUBSTANTIAL（多文件 / 新功能 / 跨模块 / 数据改）才用。

---

## 5. 项目级配置（进阶）

### 5.1 什么时候需要

- **fintech / health / 金融项目**：所有 DB 改都该当 L4 不是 L3 → 加 `dimension_overrides`
- **本项目有特殊关键路径**（如 `src/payment/` `src/auth/`）→ 加 `critical_paths` 命中升档
- **本项目不用 Trellis 用 GitHub Issues** → 加 `tool_substitutions`
- **本项目有额外维度**（如监管合规 / 隐私敏感）→ 加 `extra_dimensions`

### 5.2 文件位置 + 完整模板

在项目根目录下创建 `.claude/dispatcher.yaml`、`.openclaw/dispatcher.yaml` 或 `.codex/dispatcher.yaml`：

```yaml
project_name: my-fintech-app
project_type: fintech

dimension_overrides:
  D3:
    threshold_L4: "本项目所有 schema 改 = L4 (不论迁移)"
  D4:
    base_lift: 1                  # D4 分数全部 +1

extra_dimensions:                 # 加新维度（不替换原 5 维）
  - id: D6
    name: 监管合规
    levels: {0: 无PII, 1: 内部PII, 2: GDPR/CCPA, 3: HIPAA/金融, 4: 牌照}
    affects_L_max: true           # 参与 max(L) 计算

tool_substitutions:               # 推荐序列里替换工具名
  trellis: github_issues
  matt:grill-with-docs: gsd-spec-phase

critical_paths:                   # 命中路径升对应维度
  - path: "src/payment/"
    bump_dimension: D5            # 失败代价高
    bump_amount: 1
  - path: "src/auth/"
    bump_dimension: D4            # 权限敏感
    bump_amount: 1

upgrade_keywords:                 # 自定义关键词触发升档
  L3: ["外部 API", "队列消费"]
  L4: ["交易对账", "PII 跨境传输"]
```

### 5.3 验证生效

```bash
cd ~/your-project
# 在 Claude Code / OpenClaw / Codex 里说：
# "用 dispatcher 看一下加 payment refund 功能怎么走"
```

dispatcher 输出的"扫描结果"段应有 `override: project_name + 字段列表` —— 没出现就是 yaml 没被读到。

### 5.4 当前行为（v3.2 状态）

- `extra_dimensions.affects_L_max=true` 启用 → 判例最近邻用**部分维度匹配**：仅在 D1..D5 共有维度上算 L1 距离，输出标 "判例库无 D6+ 自定义维度参考"。**extra_dimensions 仍参与 max(L) 计算**，只是不参与判例距离
- `critical_paths` 工作机制：dispatcher LLM 对**每条**路径做语义判定（"任务是否暗示会改这个 path 下的文件"），**强制审计输出**——Phase 5 输出"扫描结果"段必须列 `critical_path_hits` 和 `critical_path_misses`，不准默默跳过。任务"是否触及 path"是语义判断不是 grep 项目目录，所以 LLM 判定是对的方案

---

## 6. 常见误用

| 坑 | 表现 | 修法 |
|---|---|---|
| **把 dispatcher 当 oracle 全信** | 不审视推荐序列直接跑 | 评分明细对照实际情况；置信度 low 时**必须**回头审反问完整性 |
| **用 dispatcher 替代 brainstorming** | 跳过需求探索直接推 L3+ 流程 | dispatcher 跑在 brainstorming **之前**（出"该用 brainstorming 这个 skill"），不替代 |
| **在文档/空目录跑** | Phase 0 全降级，输出说"非源码工作区" | cd 到真实项目目录再跑 |
| **任务描述过短** | "加个功能" / "帮我" → 大量反问还不准 | 描述含至少 1 个名词（要做什么）+ 1 个范围（前/后/全栈）+ 1 个数据动作（读/写/迁移） |
| **跑完不顺次执行推荐序列** | 跳过 #3 grill 直接写代码 | 推荐序列是**门禁清单**不是建议——⬜ 才能跳，✅ 必须做 |

---

## 7. 故障排查

### 7.1 "降级模式" 出现

> ⚠️ "降级模式：无代码库上下文，全靠你回答"

**原因**：cwd 不可读 / 不是源码项目（如文档目录）。

**修法**：

```bash
pwd                          # 确认你在哪
cd ~/your-real-project       # 换到真实项目
# 重新触发 dispatcher
```

### 7.2 "无相近判例"

> "本任务无相近判例，组合纯按 L 表给出"

**原因**：你的任务与 7 个内置判例（UI 文案 / 价格 bug / 归档 / migration / RBAC / 自动 workflow / PoC）距离都 > 4。

**修法**：参考 L 表默认组合 + 多审一次反问完整性（关键维度别漏问）。如果是常见类型的任务但无相近 → 考虑追加判例到 v4。

### 7.3 置信度 = low

**原因**：5 个维度里多个靠默认值（无证据），加权后 < 2.5。

**修法**：

- 重描述任务（补充影响范围 / 数据动作 / 用户角色）
- 给 dispatcher 答多一些反问（如果它没问够 3 题，你主动补信息）
- 或接受 low，按 Fallback 段提示加保守 buffer

### 7.4 反问太多 / 太少

**反问 4-5 题**：dispatcher 在 Fail Mode（如降级模式）—— 看 7.1
**反问 0 题**：所有维度都被关键词锚定或预填——正常，但置信度看是否真 high

---

## 8. 协作时序（与其它 skill 一起用）

```
[新任务来了]
      ↓
[dev-dispatcher]                ← 你在这里
   ├ 给 L 等级
   ├ 给 skill 调用序列
   └ 给门禁清单
      ↓
[superpowers:brainstorming]     ← 探索需求（dispatcher 推荐时跑）
      ↓
[superpowers:writing-plans]     ← 出实施计划
      ↓
[matt:grill-with-docs/grill-me] ← 锁边界 + 攻击面
      ↓
[ADR-lite]                      ← L4 才需要，写选型 + rollback
      ↓
[superpowers:test-driven-development] ← TDD
      ↓
[实施]
      ↓
[contract test / integration / e2e] ← 按门禁触发跑
      ↓
[superpowers:requesting-code-review] ← review；L4 双 review
      ↓
[人工验收 - 看 AC + 证据]
      ↓
[trellis:close-task]            ← 状态沉淀
```

**dev-dispatcher 在最前**——其它 skill 都接它的输出走。

---

## 9. 你的 dogfood 责任

dispatcher 是**实验性 skill**（v3.1.1 ready for experimental use），有 2 个已知 v4 候选 finding：

- **v4-F1**：判例库覆盖率不均——遇到 "D4=4 安全敏感 + D1=2 代码量小" 等组合时无近判例
- **v4-F2**：门禁 #4 "L1+ 且业务规则" 对"测试新增 / 重构"等边界判定模糊

**遇到 dispatcher 出错时**：

1. 把当时的任务描述 + dispatcher 输出复制下来
2. 告诉当前 agent："dispatcher 给的这个 L 等级不对，应该是 X，因为 Y"
3. agent 会决定是 v4 候选还是 dispatcher 自身 bug
4. v4 候选应记录到项目公开 issue、CHANGELOG 或后续版本计划中

**这就是持续 dogfood**——你不需要主动跑测试，平时用 dispatcher 撞到 finding 时记录就够。

---

## 10. 更多资料

- **本 skill 的 LLM 契约**：同目录 `SKILL.md`
- **决策表**：`references/decision-table.md`
- **质量门禁**：`references/quality-gates.md`
- **判例库**：`references/case-bank.md`
- **独立 grader 报告**：`tests/independent-grading-2026-05-21.md`

---

## TL;DR · 一句话

**在真实项目里说"这任务该怎么搞 / 该走 L 几"**——dispatcher 给你等级 + skill 序列 + 门禁；按推荐顺次主动调每个 skill；撞到不对劲时反馈。
