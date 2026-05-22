# Case Bank · 7 判例 + 预打分 (v3.2)

> 与 Trellis, Matt, and Superpowers workflow notes §5-11 1:1。

新任务打 D1..D5 分后按 **L1 距离**（曼哈顿距离）找最近 1-2 判例作为类比参考写进输出末段。

## 1. L1 距离公式与阈值

```
distance(task, case) = Σ|task.Di - case.Di|,  i = 1..N

  N = 5（默认）
  N > 5 当 extra_dimensions 启用 → 触发 "跳过判例最近邻"（见 SKILL.md §Phase 3）
```

**阈值规则**（**v2 修 I8 统一阈值**）：

| 距离 | 行为 |
|---|---|
| ≤ 2 | top-1 + top-2 都列 |
| (2, 4] | 仅 top-1，标注"参考意义有限" |
| > 4 | 标注"无相近判例，组合纯按 L 表给出，可能需 dogfood 后补判例" |

**Tiebreaker**（v3.1 三段式，详见 SKILL.md §Phase 3）：

1. **Spike 关键词路由**：任务含 "评估/试用/PoC/Spike/比较/探索" → 走 #7；无则排除 #7
2. **数字 L 取高**（保守原则——错杀好过漏过）
3. **维度匹配度**：与任务向量逐位等值数最多者

## 2. 7 判例向量表（**v3 由独立 grader subagent fresh-context 验证**）

| # | 案例 | D1 | D2 | D3 | D4 | D5 | L=max | source notes 节 | 触发 §2 关键词 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | UI 文案 + 间距 | 1 | 1 | 0 | 0 | 0 | L1 | §5 | "文案" → D1=1 |
| 2 | 价格格式化函数负数折扣 bug | 1 | 1 | 0 | 0 | 1 | L1 | §6 | — |
| 3 | 项目归档（前端按钮 + 后端 API + 状态字段 + 列表筛选） | **3** | 3 | 2 | **2** | 2 | L3 | §7 | "跨模块" → D1=3；"API" → D2=3 |
| 4 | 用户表 billing_status migration | **3** | 2 | 4 | 2 | 3 | L4 | §8 | "多模块" → D1=3；"数据迁移" → D3=4；"billing/支付" → D5=3 |
| 5 | RBAC → PBAC 改造 | 4 | 3 | **4** | 4 | 4 | L4 | §9 | "架构" → D1=4；"鉴权架构/安全" → D4=4；"数据迁移" → D3=4 |
| 6 | 自动 PR/测试/汇报 workflow | 3 | 4 | 2 | 3 | **4** | L4 | §10 | "自动化写操作/自动 PR" → D5=4 |
| 7 | 评估替换图表库 PoC | 1 | 1 | 0 | 0 | 0 | **Spike** | §11 | — |

**v2 → v3 修正记录**（由 [tests/independent-grading-2026-05-21.md](../tests/independent-grading-2026-05-21.md) 独立 grader fresh-context 验证）：

| 判例 | 维度 | v2 | v3 | 理由 |
|---|---|---|---|---|
| #3 | D1 | 2 | **3** | 违反 §2 "跨模块" 关键词锚定（描述含前端+后端两大模块） |
| #3 | D4 | 1 | **2** | 归档是"本用户写"=2，不是"本用户受限读"=1 |
| #4 | D1 | 2 | **3** | source notes 原文"多模块"措辞 + §2 "多模块"→3 |
| #5 | D3 | 3 | **4** | RBAC→PBAC 必含 role→policy 数据迁移，与 #4 billing migration 对齐 |
| #6 | D5 | 3 | **4** | 违反 §2 "自动化写操作/自动 PR"→4 关键词锚定 |

**所有修正不改变 max(L)**——但 D 向量是 L1 最近邻算法输入，错值导致 dispatcher 指错判例（功能性 bug 非审美 bug）。

**v2 漏修反思**：v2 抽查暴露 #5 D3 后只改了 #5，没意识到这是**模式问题**——D 向量与 §2 §2 关键词脱节有 4 处。**自审仅改单点，独立 grader 暴露模式**。这是 [[self-audit-severity-bias]] 规则的又一次实证。

**判例 #7 Spike**：保留 "Spike" L 标，**dispatcher 检测到 #7 为最近邻时切走 [quality-gates Spike 分支](quality-gates.md#2-spike-分支门禁)**，不走 L0-L4 标准门禁。

## 3. 各判例的关键门禁要点（dispatcher 套例时引用）

### #1 UI 文案 + 间距 (L1)

- **关键**：build/lint/smoke 之一足够；**不顺手重构**；最小 diff
- **质量要点**：L0/L1 不是"不验证"，最低门禁是 build/lint/smoke 之一

### #2 价格格式化 bug (L1)

- **关键**：先复现（`superpowers:systematic-debugging`）再修；TDD 红绿；负数/零/正常价格都覆盖
- **质量要点**：L1 可以不 grill，但**不能跳复现和测试**；禁止猜测式补丁

### #3 项目归档 - 前后端联动 (L3)

- **关键**：contract test 前置（D2=3 触发门禁 #5）；归档权限矩阵、可恢复性、列表行为、错误态闭环；review blocking=0
- **质量要点**：L2+ review 不应叫"可选"，至少要有一次独立审查

### #4 用户表 billing_status migration (L4)

- **关键**：`matt:grill-with-docs` 锁状态枚举/空值/历史数据/权限影响；ADR-lite 含 rollback；characterization tests 锁旧；migration dry-run 可重复可回滚；测试覆盖**迁移前 / 迁移中 / 迁移后**
- **质量要点**：DB 变更不是"代码任务"，是"数据状态迁移任务"

### #5 RBAC → PBAC 改造 (L4)

- **关键**：matt:grill-with-docs 锁旧权限矩阵 + 新 policy schema；`matt:grill-me` 攻击面 + 迁移风险；ADR 含替代方案与 rollback；characterization tests 锁旧行为**先行**；feature flag / canary 灰度；**double review (architecture + security)**——分别用 `superpowers:requesting-code-review` with reviewer-role
- **质量要点**：L4 核心不是"更强模型写代码"，而是架构决策、旧行为锁定、回滚、灰度和安全审查
- **D3 修正轨迹**：v1=2 → v2=3（reviewer 抽查暴露）→ v3=**4**（独立 grader 确认与 #4 billing migration 同为数据迁移类）。RBAC→PBAC 必含 role→policy 历史数据迁移，否则用户全失权限

### #6 自动 PR/测试/汇报 workflow (L4)

- **关键**：dry-run 必需；幂等性测试；失败恢复；重复触发；权限最小化；sandbox e2e 不碰生产；security review；未经确认不放权写真实资源
- **质量要点**：AI 输出默认不可信；必须有 dry-run 和权限边界；自动化任务必测幂等性

### #7 PoC / Spike

- **关键**：明确"不进生产"；timebox plan；隔离 demo branch；评估维度先列清；决策可选 ADR
- **质量要点**：Spike 质量来自**边界管理**不来自测试覆盖率；最危险的是把 PoC 当 production code 合进去
- **dispatcher 行为**：判例 #7 为最近邻 → 走 [quality-gates Spike 分支](quality-gates.md#2-spike-分支门禁)

## 4. 最近邻查询示例（依 v3 修正后向量）

新任务 = "用户表加 deleted_at 字段做软删除 + 迁移历史用户" 打分 (3, 2, 4, 2, 3)
（按 §2 升档关键词锚定：含"用户表+迁移"+ 跨多文件，所以 D1=3 不是 v2 example 的 2）

| 判例 | v3 向量 | L1 距离 |
|---|---|---|
| #1 | (1,1,0,0,0) | 2+1+4+2+3 = 12 |
| #2 | (1,1,0,0,1) | 2+1+4+2+2 = 11 |
| #3 | (3,3,2,2,2) | 0+1+2+0+1 = 4 |
| **#4** | **(3,2,4,2,3)** | **0+0+0+0+0 = 0 ← 最近** |
| #5 | (4,3,4,4,4) | 1+1+0+2+1 = 5 |
| #6 | (3,4,2,3,4) | 0+2+2+1+1 = 6 |
| #7 | (1,1,0,0,0) | 12 |

→ 最近 #4 (距离=0)。dispatcher 输出 "本任务最像 #4 用户表 billing_status migration，套此例门禁 (含 dry-run)"。
→ top-2 = #3 (距离=4)，落在 (2,4] 区间 → 标 "参考意义有限" 不强制套例。

## 5. 自定义维度场景（extra_dimensions 启用，v3.2 修正）

当项目 `.claude/dispatcher.yaml`, `.openclaw/dispatcher.yaml`, or `.codex/dispatcher.yaml` 启用 `extra_dimensions[].affects_L_max=true`：

- 任务向量变 5+N 维，判例向量仍 5 维
- **v3.2 修法：部分维度匹配**——仅在 D1..D5 共有维度上算 L1 距离（不再跳过判例），输出时显式标 "判例库无 D6+ 自定义维度参考，最近邻基于 5 维（D1..D5）计算"
- `affects_L_max=true` 的额外维度仍参与 `max(L)` 计算，但**不参与**判例距离
- `affects_L_max=false` 的额外维度仅信息披露，判例最近邻完全走标准 5 维
- 门禁触发条件按 L + 触发维度照常扫

**v3.1 → v3.2 修法对比**：

| 行为 | v3.1（跳过） | v3.2（部分匹配） |
|---|---|---|
| 判例最近邻 | 完全跳过，输出 "无可比基准" | 5 维算 L1 距离，给出 top-N 判例 |
| 用户体感 | 失去类比参考 | 仍有 5 维参考 + 显式提示 D6+ 不算 |
| 风险 | 安全但丢能力 | D6+ 高分判例可能被遗漏 → 用 fallback 段补充提示 |

## 6. dogfood 追加机制（v2 candidate，本期不实现）

未来当新任务与全部 7 判例 L1 距离 > 4 时，dispatcher 提示用户审阅本案的解；approve 后回写 case-bank.md 作为第 8 判例。

本期：距离 > 4 时仅输出"本任务无相近判例"提醒。

## 7. 判例自洽性测

每个判例的 D 向量应能由独立 LLM 读 source notes 描述后打出相同向量。验证 spec 见 [tests/case-bank-self-consistency.md](../tests/case-bank-self-consistency.md)。
