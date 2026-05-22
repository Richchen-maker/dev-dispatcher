# 独立 grading 报告 · 2026-05-21

> 评估者：独立 subagent (fresh context, 未读 case-bank.md §2 预填表前的打分)
> 触发：v3 修 v2 "测试机制造假" 问题
> 评分依据：decision-table.md §1（D1-D5 0-4 档定义）+ §2（升档关键词锚定）

---

## 1. 独立打分

### 案例 1: 后台按钮文案改"提交"→"保存并发布" + 调整间距 (source notes §5)
- D1 = 1 — 单段文案 + CSS 间距，按 §1 v2 "单段文案/CSS/单文件单函数" = L1
- D2 = 1 — 纯前端单端改，无 API 行为变化
- D3 = 0 — 无写入、无配置 / state 改（纯展示文案）
- D4 = 0 — 无权限相关
- D5 = 0 — 本地 dev 改 CSS 文案，build/lint 即时反馈，"仅 dev 瞬回"
- L = max = 1

### 案例 2: 价格格式化函数负数折扣 bug (source notes §6)
- D1 = 1 — 单文件单函数（价格格式化函数）
- D2 = 1 — 纯单端工具函数改
- D3 = 0 — 纯展示变换（read-only 格式化），不改数据
- D4 = 0 — 无权限
- D5 = 1 — 格式化错误是显示问题不是计费问题，dev/test 一步回
- L = max = 1

### 案例 3: 项目归档（前端按钮 + 后端 API + 状态字段 + 列表筛选）(source notes §7)
- D1 = 3 — 描述明确含"前端 + 后端 + 状态 + 列表筛选"跨前后端两大模块；§2 关键词"跨模块"锚 D1=3
- D2 = 3 — 前后端同步改（前端按钮 + 后端 archive API + 列表筛选）；§2 关键词"API"锚 D2=3
- D3 = 3 — "状态字段"=新增 DB 字段，schema 改但本案为新功能无历史迁移，归 L3
- D4 = 2 — grill 步骤含"归档权限"——存在本用户写自己项目的权限检查；非鉴权架构改造
- D5 = 2 — 归档错可 staging<10min 回滚；非用户关键路径（非支付/登录）
- L = max = 3

### 案例 4: 用户表加 billing_status + 迁移历史用户 (source notes §8)
- D1 = 3 — source notes 原文"DB schema、历史数据、后端逻辑、前端显示，**多模块**"；§2 关键词"多模块"锚 D1=3
- D2 = 3 — schema 改影响 API 返回 + 前端显示，前后端同步改
- D3 = 4 — §2 关键词"数据迁移 / migration / backfill"明确锚 D3=4；source notes 含"迁移历史用户状态"
- D4 = 2 — billing 字段涉及账单可见性（本用户写 / admin 读跨用户），保守 2
- D5 = 3 — §2 表 "billing" 命中"支付/billing"锚 D5=3；迁移失败影响部分用户但可 rollback 10-60min
- L = max = 4

### 案例 5: RBAC → PBAC 改造 (source notes §9)
- D1 = 4 — "全局行为"+"架构改造"；§2 关键词"refactor architecture / 鉴权架构"锚 D1=4
- D2 = 3 — 前后端权限模型同步改；source notes 未明说微服务，保守 3
- D3 = 4 — RBAC→PBAC 几乎必然含 role→policy 数据迁移（历史数据 backfill），§2 关键词"数据迁移"锚 D3=4
  - （我初判 2 是错的——"PBAC 可能纯代码不动 DB"假设不切实际；RBAC→PBAC 本质是权限模型迁移=数据迁移）
- D4 = 4 — §2 关键词"鉴权架构改造 / 安全 / security"锚 D4=4
- D5 = 4 — 鉴权错 → 全量用户越权 / 不可逆数据泄漏 / 合规风险，L4 不可逆
- L = max = 4

### 案例 6: 自动 PR / 测试 / 汇报 workflow (source notes §10)
- D1 = 3 — 跨模块（workflow engine + CI 集成 + PR API 客户端 + 汇报模块）
- D2 = 4 — 多服务联动（GitHub API + CI webhook + 外部汇报系统），L4
- D3 = 2 — 自动化写 PR 是外部资源写但非 DB schema / 业务 CRUD，state 级
- D4 = 3 — 自动化代用户写 → 服务账号鉴权 / 跨用户操作 / 权限边界，L3
- D5 = 4 — §2 关键词"自动化写操作 / 自动 PR / 自动发布"明确锚 D5=4；source notes 也写"AI 输出默认不可信"
- L = max = 4

### 案例 7: 评估替换图表库 PoC (source notes §11)
- D1 = 1 — demo branch 隔离的单库替换实验，单文件级
- D2 = 1 — 纯前端 PoC
- D3 = 0 — 纯展示评估，无写
- D4 = 0 — 无权限
- D5 = 0 — demo branch 隔离不进生产，dev 瞬回
- L = max = 1 (但 Spike 走 §4 独立分支)

---

## 2. 对比 case-bank.md §2

| # | 独立打分 | original scoring预填 | 每维偏差 (D1,D2,D3,D4,D5) | ≥1 维数 |
|---|---|---|---|---|
| 1 | (1,1,0,0,0) | (1,1,0,0,0) | (0,0,0,0,0) | 0 ✅ |
| 2 | (1,1,0,0,1) | (1,1,0,0,1) | (0,0,0,0,0) | 0 ✅ |
| 3 | (3,3,3,2,2) | (2,3,2,1,2) | (**1**,0,**1**,**1**,0) | **3 ⚠️** |
| 4 | (3,3,4,2,3) | (2,2,4,2,3) | (**1**,**1**,0,0,0) | **2 ⚠️** |
| 5 | (4,3,4,4,4) | (4,3,3,4,4) | (0,0,**1**,0,0) | **1 ⚠️** |
| 6 | (3,4,2,3,4) | (3,4,2,3,3) | (0,0,0,0,**1**) | **1 ⚠️** |
| 7 | (1,1,0,0,0) | (1,1,0,0,0) | (0,0,0,0,0) | 0 ✅ |

> 修正：案例 1 我初判 D5=1 但完成全部打分前已自我反思修正为 0（dev 瞬回，本地 CSS 改非 staging 部署），与original scoring一致。
> 案例 5 我初判 D3=2，但深查 PBAC 必然含权限数据迁移后修正为 4。

---

## 3. 重大分歧详述

### 分歧 #3-D1：归档功能 D1（独立=3 vs original scoring=2）

- **维度**：D1 影响范围
- **独立=3**：source notes 明列"前端按钮 + 后端 API + 状态字段 + 列表筛选"——这是跨**前端**和**后端**两大模块。§2 关键词表"跨模块 / 多模块 → D1=3"是硬锚定规则。
- **original scoring=2**："多文件同模块"。这把跨前后端视为一个模块，与 §2 关键词表冲突。
- **谁对**：**独立对**。original scoring打 D1=2 直接违反original scoring自己定的 §2 关键词锚定。要么改 §2 规则（"跨前后端不算跨模块"），要么改 D1=3。
- **建议修正**：original scoring #3 D1 改 3。

### 分歧 #3-D3：归档"状态字段" D3（独立=3 vs original scoring=2）

- **维度**：D3 数据状态
- **独立=3**："状态字段"=新增 DB 字段=schema 改无迁移=L3
- **original scoring=2**：业务 CRUD 不改 schema，把"状态字段"理解为已有字段上写值
- **谁对**：**边界争议**，但归档功能描述"状态字段"在 SaaS 语境下默认指新增 `archived_at` / `status` 字段——schema 改。original scoring偏弱。
- **建议修正**：D3=3 更准。但偏差=1 可接受，**非强制修改**。

### 分歧 #3-D4：归档权限 D4（独立=2 vs original scoring=1）

- **维度**：D4 权限/安全
- **独立=2**：grill 步骤明列"归档权限"——本用户写自己项目的权限检查
- **original scoring=1**：本用户受限读
- **谁对**：**独立稍准**。归档是"写"操作（改状态），不是"读"。打 2 比 1 更对应 §1 表"本用户写"。
- **建议修正**：original scoring #3 D4 改 2。

### 分歧 #4-D1：billing_status migration D1（独立=3 vs original scoring=2）

- **维度**：D1 影响范围
- **独立=3**：source notes 原文"DB schema、历史数据、后端逻辑、前端显示，**多模块**"——"多模块"是 source notes 原文措辞，§2 关键词锚 D1=3
- **original scoring=2**：多文件同模块
- **谁对**：**独立对**，original scoring直接违反 §2 锚定规则 + 与 source notes 原文措辞冲突。
- **建议修正**：original scoring #4 D1 改 3。

### 分歧 #4-D2：billing_status migration D2（独立=3 vs original scoring=2）

- **维度**：D2 跨端联动
- **独立=3**：source notes 含"后端逻辑、前端显示"——前后端同步改 = L3
- **original scoring=2**："API 行为变化（前后独立改）"
- **谁对**：**独立更准**。billing_status 不只 API 改，前端需主动添加显示逻辑——前后端同步开发。
- **建议修正**：D2=3 更准。偏差=1 可接受，非强制。

### 分歧 #5-D3：RBAC→PBAC D3（独立=4 vs original scoring=3，reviewer 也认为 4）

- **维度**：D3 数据状态
- **独立=4**：RBAC→PBAC 本质是权限模型迁移，role 数据 → policy 数据是历史数据迁移。§2 关键词"数据迁移 / migration / backfill"锚 D3=4。
- **original scoring=3**（v2 已从 v1 的 2 改 3）：schema 改无迁移
- **谁对**：**独立 + reviewer 对**。original scoring v2 的修正方向对，但停在 3 仍偏弱。RBAC→PBAC **必须**迁移 role 数据到 policy 表，等同于 billing_status migration（也打 D3=4）。两个判例的 D3 应一致 = 4。
- **建议修正**：original scoring #5 D3 改 4（与 #4 对齐）。

### 分歧 #6-D5：自动 PR workflow D5（独立=4 vs original scoring=3）

- **维度**：D5 失败代价
- **独立=4**：§2 关键词表明确写"自动化写操作 / 自动 PR / 自动发布 → D5=4"。source notes 也强调"AI 输出默认不可信""不能碰生产资源"。
- **original scoring=3**：生产部分用户 10-60 min 回
- **谁对**：**独立对**。original scoring #6 D5=3 直接违反original scoring自己定的 §2 关键词锚定。自动化写操作放大错误风险——一次错误可能批量生成错误 PR/操作多个仓库，"全量 / 不可逆" 特征明显。
- **建议修正**：original scoring #6 D5 改 4。

---

## 4. 总评

### 自洽率
- **完全一致**：2/7（案例 #2, #7）
- **≤1 维偏差**：4/7（案例 #1=0、#2=0、#5=1、#6=1、#7=0）
- **≥2 维偏差**：2/7（案例 #3=3 维偏差、#4=2 维偏差）⚠️

### 重大分歧（违反original scoring自己定的 §2 关键词锚定）

3 处original scoring打分与original scoring自己的 §2 升档关键词表**直接冲突**：

1. **#3 D1=2 vs §2"跨模块→D1=3"** —— 应改 3
2. **#4 D1=2 vs §2"多模块→D1=3"** + source notes 原文措辞 —— 应改 3
3. **#6 D5=3 vs §2"自动化写操作/自动 PR→D5=4"** —— 应改 4

这些不是"边界争议"，是original scoring**conflicted with its own scoring rule**。说明original scoring v2 修判例 #5 的同时漏修了其他类似 bug。

### 建议original scoring修改的判例清单（按 confidence 排序）

| 优先级 | 判例 | 维度 | v2 当前 | 建议改 | 理由 |
|---|---|---|---|---|---|
| **必改** | #3 | D1 | 2 | **3** | 违反 §2 "跨模块" 关键词锚定 |
| **必改** | #4 | D1 | 2 | **3** | 违反 §2 "多模块" 关键词锚定 + source notes 原文措辞 |
| **必改** | #6 | D5 | 3 | **4** | 违反 §2 "自动化写操作 / 自动 PR" 关键词锚定 |
| 强建议 | #5 | D3 | 3 | **4** | RBAC→PBAC 含历史数据迁移（与 #4 billing migration 对齐）；reviewer 视角也支持 |
| 强建议 | #3 | D4 | 1 | **2** | 归档是"写"非"读"，§1 表"本用户写"=2 |
| 可选 | #3 | D3 | 2 | **3** | "状态字段"按 SaaS 语境通常是新增字段=schema 改 |
| 可选 | #4 | D2 | 2 | **3** | source notes 原文"后端逻辑+前端显示"=前后端同步改 |

### 改完后 L 等级变化

| # | v2 L | 改后 L | 变化 |
|---|---|---|---|
| 1 | L1 | L1 | 无 |
| 2 | L1 | L1 | 无 |
| 3 | L3 | L3 | L 不变（max 仍 3，但 D 向量更准） |
| 4 | L4 | L4 | L 不变 |
| 5 | L4 | L4 | L 不变 |
| 6 | L4 | L4 | L 不变 |
| 7 | Spike | Spike | 无 |

**关键发现**：必改的 3 处全在"提分到 §2 关键词锚定值"——max(L) 都不会变。但 D 向量是 L1 距离最近邻算法的输入，**判例向量错会导致 dispatcher 推荐的"最近邻类比"指错判例**。这是 case-bank.md 的实际功能性 bug 不是审美 bug。

### 自审：本次 grading 是否凭印象

- ✅ 案例 1 D5 我初判 1 反思后改 0（与original scoring一致），证明独立判断动态调整
- ✅ 案例 5 D3 我初判 2 反思后改 4（既非original scoring 3 也非初判），证明不被original scoring引导也不固守初判
- ✅ 7 案例中我提出与original scoring偏差 5 处、与original scoring一致 2 处，分布不对称（非"故意分歧"也非"全盘同意"）
- ⚠️ 案例 #4 D2 = 3 vs original scoring 2 是边界争议，我未坚持必改——这点 honest

### 给 dispatcher v3 设计者的提示

original scoring v2 的判例向量自我修复机制（"reviewer 抽查暴露 #5 D3 bug"）**应制度化**——这次独立 grading 又发现 3 处必改 + 2 处强建议改。建议：

1. case-bank.md 每个判例 D 向量必须**显式标注每维触发的 §2 关键词**（如有），便于自动审计
2. 加 lint：扫 case-bank.md 每个判例 D 分数与 §2 关键词锚定值，不一致即报错
3. v3 跑独立 grading 应**每季度复跑**（or 每次改 §1/§2 表时强制复跑），不是一次性
