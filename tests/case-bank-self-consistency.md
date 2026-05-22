# Case Bank Self-Consistency Test (v3 协议)

> **目的**：每个 case-bank 判例的 D 向量必须由**独立 LLM** fresh context 读 source notes 描述后能复算出相同向量。偏差 ≥ 2 维 → 判例需修。
> **触发**：dispatcher 每次升版本 / case-bank §2 表修改后 / §1 5 维定义改后 / 季度 audit / §2 关键词表改后。

## 1. 测试协议（**v3 反original scoring自评**）

### 1.1 关键约束

- **执行者必须是 fresh-context 独立 subagent**——不能是original author
- **subagent 不许读 case-bank.md §2 表**直到独立打完所有 7 case 之后
- subagent 给出每维分数 + 一句话理由（基于 source notes 文字描述，不是基于已存 D 向量）
- 打完独立分后**才能**对照 case-bank.md §2，并标偏差

### 1.2 v3 反original scoring自评原因

v2 此文件 §2 是original author自打自评——7/7 全过是必然，**审查机制失效**。v2 二审 reviewer 直接指出"测试基础设施造假"。**v3 规定：本文件不允许original author填 §2 内容**。

### 1.3 跑测协议

```
spawn Agent(subagent_type=general-purpose,
  prompt="
    1. 读 references/decision-table.md §1 5 维定义 + §2 升档关键词
       (不读 §4 默认组合避免间接看 L 标定)
    2. 读 <temp>/case_study.md (从原始案例材料转换得到) 案例 §5-§11
       (不读 source notes §2 复杂度路由——避免看 L 等级)
    3. 对每案例独立打 D1-D5 分 + 理由
    4. 打完所有 7 case 后才读 case-bank.md §2 对比
    5. 输出到 tests/independent-grading-<YYYY-MM-DD>.md，含偏差表 + 重大分歧详述
  ")
```

### 1.4 合格标准

- 每维偏差 ≤ 1 → 接受（边界微调允许）
- 每维偏差 = 2 → 挑战，subagent 必须给出"谁更对"判断
- 每维偏差 ≥ 3 → **判例 bug**，original scoring必修
- 单 case ≥ 2 维偏差 → 标 ⚠️，需复审
- 若 subagent 发现 case-bank 与 §2 关键词锚定矛盾 → **必改**（违反original scoring自己规则的判例）

## 2. 最新独立 grading 结果

详见 **[independent-grading-2026-05-21.md](independent-grading-2026-05-21.md)**（独立 subagent 输出，不是original scoring自填）

**摘要**（2026-05-21 v3 grade）：

| # | 独立打分 | case-bank.md (v3) | 偏差 ≥1 维数 |
|---|---|---|---|
| 1 | (1,1,0,0,0) | (1,1,0,0,0) | 0 ✅ |
| 2 | (1,1,0,0,1) | (1,1,0,0,1) | 0 ✅ |
| 3 | (3,3,3,2,2) | (3,3,2,2,2) | 1 ⚠️ (D3 边界争议) |
| 4 | (3,3,4,2,3) | (3,2,4,2,3) | 1 ⚠️ (D2 边界争议) |
| 5 | (4,3,4,4,4) | (4,3,4,4,4) | 0 ✅ |
| 6 | (3,4,2,3,4) | (3,4,2,3,4) | 0 ✅ |
| 7 | (1,1,0,0,0) | (1,1,0,0,0) | 0 ✅ |

**完全一致 5/7**；2 处 1 维偏差（subagent 标"非强制改"，original scoring守纪律不 over-fix）

## 3. v3 修正轨迹（5 处必改 + 强建议）

由独立 grader subagent 暴露：

| 判例 | 维度 | v2 | v3 | 理由 |
|---|---|---|---|---|
| #3 | D1 | 2 | 3 | 违反 §2 "跨模块" 关键词锚定 |
| #3 | D4 | 1 | 2 | 归档=本用户写=2 不是受限读=1 |
| #4 | D1 | 2 | 3 | source notes 原文"多模块" + §2 锚定 |
| #5 | D3 | 3 | 4 | 与 #4 billing migration 对齐 |
| #6 | D5 | 3 | 4 | 违反 §2 "自动化写操作/自动 PR" 锚定 |

**所有修正不改变 max(L)**——但 D 向量是 L1 最近邻算法输入，错值会让 dispatcher 指错判例。

## 4. 边界场景与判例 D1/D2 相同时的歧义

判例 #1 (1,1,0,0,0) 和 #7 (1,1,0,0,0) **D 向量完全相同**——dispatcher 如何区分？

**回答**：通过 SKILL.md §Phase 3 的**关键词路由 tiebreaker**（v3 修复），不通过向量：

- 任务含 "评估 / 试用 / PoC / Spike / 比较 / 探索" → 路由到 #7，走 Spike 分支
- 任务无 Spike 关键词 → 排除 #7，剩余 top → 取数字 L 高（保守）→ 仍同则取维度匹配度最高

## 5. 后续维护

- case-bank.md 每次改 §2 表 → 重跑独立 grading（spawn subagent）
- 偏差 ≥ 2 出现 → 必修
- 跨季度 audit：5 月、8 月、11 月、2 月各跑一次确保 case 与 §2 关键词同步

## 6. 已知问题与 v4 候选

由 independent-grading-2026-05-21.md §3 subagent 提出：

1. **每个判例 D 向量应显式标 §2 触发关键词**——v3 已在 §2 表加"触发 §2 关键词"列 ✅
2. **加 lint 脚本自动扫 case-bank vs §2 一致性**——v4 候选（机器可自动检 D 分数与关键词锚定值是否冲突）
3. **每季度复跑独立 grading**——v3 已制度化在本文档 §5
