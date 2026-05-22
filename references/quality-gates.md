# Quality Gates · 10 条 + Spike 分支 (v3.1)

> 与 Trellis, Matt, and Superpowers workflow notes §14 1:1。

dispatcher 按 L + 触发维度逐条扫，标 ✅ / ⬜，列入输出。

## 1. 10 条门禁

| # | 门禁 | 触发条件 | source notes ref |
|---|---|---|---|
| 1 | **单一事实源**：项目状态只认 Trellis；其它文档不立任务真相 | 全部 | §14.1 |
| 2 | **先 AC 后代码**：无 Acceptance Criteria 不许进入实现 | L1+ | §14.2 |
| 3 | **跨模块/API/DB/权限任务必须 `matt:grill-with-docs`** | L2+ 且 D1≥3 或 D2≥2 或 D3≥3 或 D4≥3 | §14.3 |
| 4 | **业务逻辑/bugfix/规则变更必须 TDD 或 characterization test** | L1+ **且涉及业务规则/逻辑分支/规则变更**（非配置/重构/工具升级） | §14.4 |
| 5 | **前后端联动必须 contract test 前置** | **D2 ≥ 3**（前后端同步改）；D2=2 仅 API 行为变化可省略，但建议加 API 文档变更说明 | §14.5 |
| 6 | **用户可见关键路径必须 e2e smoke；发布前跑 full e2e** | L3+ | §14.6 |
| 7 | **review 按风险分级强制**：L2+ 至少一次独立 review；L4 双 review = architecture review + security review | L2+ | §14.7 |
| 8 | **失败时必须 `superpowers:systematic-debugging`，禁止猜测式连续补丁** | 全部 | §14.8 |
| 9 | **DB/权限/支付/安全/自动化写操作必须有 rollback / dry-run** | L3+ **且 D3 ≥ 3 或 D4 ≥ 3** | §14.9 |
| 10 | **人工验收只看 AC 和证据，不接受"感觉完成"** | L1+ | §14.10 |

**v2 修正说明**：

- **#4 触发条件改窄**（**v2 修 I1**）：之前示例把 L1+ 任何任务都标 ✅ → 此 v2 严格 "L1+ **且**涉及业务规则" 才触发，否则 ⬜（重构/配置/工具升级不强制 TDD）
- **#5 触发条件精确**（**v2 修 I3**）："前后端联动" 定义 = **D2 ≥ 3**；D2 = 2（API 行为变化）触发 ⬜ 但建议补 API 文档
- **#7 双 review 显式工具名**（**v2 修 I2**）：
  - architecture review = `superpowers:requesting-code-review` with `reviewer-role=architect`
  - security review = `superpowers:requesting-code-review` with `reviewer-role=security`
  - （若项目装了独立 architecture-review / security-review skill 则优先用）

## 2. Spike 分支门禁（**v2 新增**，**修 I10**）

Spike 任务（判例 #7 类）**不走** L0-L4 标准门禁，走专门组合：

| # | 门禁 | 触发 |
|---|---|---|
| 1 | 单一事实源（Trellis spike task） | 全部 Spike |
| 8 | systematic-debugging（探索失败时不准猜） | 全部 Spike |
| S1 | **明确"不进生产"** | 全部 Spike |
| S2 | **timebox plan** | 全部 Spike |
| S3 | **隔离 demo branch** | 全部 Spike |
| S4 | **评估维度先列清** | 全部 Spike |
| S5 | **决策可选 ADR** | Spike 决定"采用" 时 |

dispatcher 检测到判例最近邻为 #7 时切到此分支，输出 "Spike 路径：跳过 L0-L4 标准门禁，走 #1+#8+S1-S5"。

## 3. 触发逻辑示例

### 示例 A：L3 任务 "项目归档**业务规则**变更（前端按钮 + 后端 API + 状态字段 + 列表筛选）"

打分 (D1=**3**, D2=3, D3=2, D4=**2**, D5=2) → L = max = 3
（v3.1 修 v3-C2：D1=2→3 因跨前后端两大模块；D4=1→2 因归档是本用户写）

| # | 触发 | 理由 |
|---|---|---|
| #1 | ✅ | 全部 |
| #2 | ✅ | L1+ |
| #3 | ✅ | L2+ 且 D1≥3（跨模块）+ D2≥3 |
| #4 | ✅ | L1+ 且**涉及业务规则**（归档是业务规则变更，非纯重构） |
| #5 | ✅ | D2 ≥ 3 |
| #6 | ✅ | L3+ |
| #7 | ✅ | L2+；非 L4 不双 review |
| #8 | ✅ | 全部 |
| #9 | ⬜ | D3=2 + D4=2 都未到 3 |
| #10 | ✅ | L1+ |

### 示例 B：L4 任务 "用户表加 billing_status 字段 + 迁移历史用户" (D1=**3**, D2=2, D3=4, D4=**2**, D5=3)

（v3.1 修 v3-C2：D1=2→3 因 source notes 原文 "多模块"；D4=3→2 因 billing 字段本用户写非鉴权改造）

| # | 触发 | 理由 |
|---|---|---|
| #1 | ✅ | 全部 |
| #2 | ✅ | L1+ |
| #3 | ✅ | L2+ 且 D3≥3（schema 改）+ D1≥3（多模块） |
| #4 | ✅ | L1+ 且涉及业务规则（billing 状态机变更） |
| #5 | ⬜ | D2 = 2，非 ≥ 3（API 变化但前后可独立改；建议补 API 文档变更说明） |
| #6 | ✅ | L3+ |
| #7 | ✅ | **L4 → 双 review (architecture + security)** |
| #8 | ✅ | 全部 |
| #9 | ✅ | D3 ≥ 3（D4=2 未到 3，但 D3 已锁） |
| #10 | ✅ | L1+ |

### 示例 C：L0 任务 "在 README 加一段使用说明" (D1=0, D2=0, D3=0, D4=0, D5=0)

| # | 触发 | 理由 |
|---|---|---|
| #1 | ✅ | 全部 |
| 2-7 | ⬜ | L0，全不触发（无 AC、无 grill、无 test、无 e2e、无 review） |
| #8 | ✅ | 全部（即使 L0 失败也不准猜） |
| #9 | ⬜ | L0 |
| #10 | ⬜ | L0 不强制 |

**关键**：L0 仍触发 #1（事实源）+ #8（不准猜）—— 任何等级都立的 floor。

### 示例 D：Spike 任务 "评估替换 Recharts 为 Apache ECharts" (D1=1, D2=1, D3=0, D4=0, D5=0)

判例最近邻 = #7 → 走 Spike 分支：

| 触发 |
|---|
| ✅ #1 单一事实源（trellis:create-spike） |
| ✅ #8 systematic-debugging |
| ✅ S1 不进生产 |
| ✅ S2 timebox plan |
| ✅ S3 demo branch 隔离 |
| ✅ S4 评估维度先列清（性能/捆绑大小/learning curve/maintenance） |
| ⬜ S5 ADR（仅当决定"采用"时） |
