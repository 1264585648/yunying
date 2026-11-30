# Growth OS · 全平台内容矩阵与获客架构（V1）

**阶段：架构草案 / 尚未编码** · **设计目标：低成本、模块化、可替换、先试点再放量**

## 1. 业务全局架构

```mermaid
flowchart TB
  classDef core fill:#EEF4FD,stroke:#2176FD,color:#1F2937,stroke-width:1.5px
  classDef module fill:#FFFFFF,stroke:#CBD5E1,color:#1F2937
  classDef base fill:#EAF9F0,stroke:#86B7A2,color:#166534
  classDef adapter fill:#F4F6FA,stroke:#CBD5E1,color:#334155

  OP["统一运营工作台<br/>产品 · 选题 · 内容日历 · 账号 · 实验 · 线索 · 报表"]:::core

  subgraph ENGINE["增长核心引擎"]
    direction LR
    INT["情报引擎<br/>RSS / X / GitHub / 趋势 / 商机评分"]:::module
    CONTENT["内容工厂<br/>母稿 / 原创改编 / 图文视频播客 / 审核"]:::core
    MATRIX["账号矩阵<br/>人设定位 / 平台授权 / 实验分组"]:::module
    POLICY["风险与策略引擎<br/>平台权限 / 版权 / 重复度 / 停止规则"]:::module
    DIST["分发调度器<br/>排期 / 审批 / 队列 / 回执 / 人工任务"]:::core
    INT --> CONTENT --> MATRIX --> POLICY --> DIST
  end

  OP --> INT
  OP --> MATRIX

  subgraph CHANNEL["独立平台适配器"]
    direction LR
    X["X"]:::adapter
    TG["Telegram"]:::adapter
    POD["播客 / RSS"]:::adapter
    XHS["小红书"]:::adapter
    XY["闲鱼"]:::adapter
    OTHER["YouTube / B站 / 抖音 / 知乎"]:::adapter
  end
  DIST --> X
  DIST --> TG
  DIST --> POD
  DIST --> XHS
  DIST --> XY
  DIST --> OTHER

  subgraph CLOSE["转化与增长闭环"]
    direction LR
    ENTRY["站内咨询 / 合规留资 / 官网 / Bot"]:::module
    CRM["统一 CRM / 商机"]:::core
    DEAL["商品 / 订单 / 交付 / 售后 / 复购"]:::module
    ANALYTICS["渠道归因 / A-B 实验 / ROI"]:::base
    ENTRY --> CRM --> DEAL --> ANALYTICS
  end
  X --> ENTRY
  TG --> ENTRY
  POD --> ENTRY
  XHS --> ENTRY
  XY --> ENTRY
  OTHER --> ENTRY
  ANALYTICS -. "优化选题与策略" .-> INT

  subgraph BASE["基础设施与横向保障"]
    direction LR
    DATA["PostgreSQL / Redis / 对象存储"]:::base
    AI["模型网关 / 知识库 / 工作流"]:::base
    SEC["RBAC / 授权密钥 / 审计 / 脱敏"]:::base
  end
  OP --- BASE
```

> 此图是**目标逻辑架构**，非现成系统实际部署图。数据流从热点情报进入内容母稿，再经账号匹配和合规预检，由分发器交给平台插件；线索及订单回流，形成反馈。

## 2. 模块边界与建议开源基座

| 子系统 / 项目目录 | 输入 | 输出 | 借鉴或复用 |
| --- | --- | --- | --- |
| `intelligence/` 情报引擎 | 允许访问的 RSS、官方 API、来源链接 | 选题、可信来源、热度与商业评分 | [RSSHub](https://github.com/DIYgod/RSSHub)、[changedetection.io](https://github.com/dgtlmoon/changedetection.io) |
| `content-studio/` 内容工厂 | 产品库、选题、授权素材 | 内容母稿、平台变体、审核记录 | 模型网关、Whisper、FFmpeg |
| `account-matrix/` 账号矩阵 | 平台授权、账号定位 | 账号能力、发布候选、实验分组 | 自研轻量服务 |
| `policy-engine/` 风险与策略 | 平台能力、版权状态、异常告警 | ALLOW / REVIEW / MANUAL / BLOCK | 自研规则引擎，版本化策略 |
| `distribution/` 分发器 | 审核通过的内容、账号、策略决策 | 排期、任务、回执、重试与人工待办 | [Postiz](https://github.com/gitroomhq/postiz-app)、[Activepieces](https://github.com/activepieces/activepieces) |
| `adapters/` 平台插件 | 统一发布任务、授权凭证 | 发布结果、授权内指标与事件 | X API、Telegram Bot API、播客 RSS 等 |
| `crm/` 线索与成交 | 用户主动咨询、授权留资、订单 | 线索、商机、服务交付、复购 | [Twenty](https://github.com/twentyhq/twenty)、[Chatwoot](https://github.com/chatwoot/chatwoot) |
| `analytics/` 分析实验 | 发布、访问、咨询、订单事件 | 归因、漏斗、渠道利润与停止建议 | Umami / 自研 SQL 报表 |

**集成策略：** 上述开源项目是候选能力，不是必须引入的微服务。第一阶段优先运行主控、PostgreSQL、Redis 和少量适配器，必要时再按需接入现成系统。具体许可证、版本与平台授权需逐项复核。

## 3. 内容资产与矩阵分发模型

```mermaid
flowchart LR
  T["Topic 选题<br/>来源与可信度"] --> M["Content Master<br/>内容母稿"]
  M --> V1["X 观点帖"]
  M --> V2["Telegram 频道稿"]
  M --> V3["小红书图文"]
  M --> V4["播客脚本"]
  M --> V5["视频与博客"]
  V1 --> R["审核队列"]
  V2 --> R
  V3 --> R
  V4 --> R
  V5 --> R
  R --> P{"平台能力与规则预检"}
  P -->|ALLOW| D["授权调度"]
  P -->|REVIEW| H["人工复核"]
  P -->|MANUAL| U["人工发布任务"]
  P -->|BLOCK| S["暂停并记录原因"]
  H --> P
  D --> F["平台适配器"]
  U --> F
  F --> E["发布回执 / 线索事件"]
```

同一母稿必须转换为符合各平台语境的**独立高质量内容**，禁止多账号重复刷屏、未经授权搬运、虚假互动。转载保留来源与许可证明，必要时只引用链接并提供原创分析。

## 4. 平台风险策略设计

`preflight(content, account, platform)` 产出四态结果，不计算“如何绕过检测”的阈值。

| 平台 | 可接入能力（以实际授权为准） | 风险与停止条件 |
| --- | --- | --- |
| X | 官方 API 发布与授权内的指标读取 | 重复内容、批量未请求回复、权限失效；出现限制立即停止 |
| Telegram | 自有 Bot、频道、用户主动开始的对话 | 陌生人群发、无许可群广告、投诉；采用频道合作或官方广告 |
| 播客 | 自有 RSS、音频托管、转录与切片 | 音视频版权、虚假陈述、来源缺失 |
| 小红书 | 草稿、审核、授权接口或人工发布 | 平台导流限制、未授权自动化、伪造口碑；不默认站外私信导流 |
| 闲鱼 | 商品素材、库存、订单交付与人工上架 | 禁售品类、未经授权上架、引导绕过站内交易 |
| YouTube 等 | 平台 API 或人工模式 | 版权、低质量重复内容、商业宣传限制 |

策略由版本号、平台、能力、账号、地区和生效时间组成。若授权失效或平台发出警告，自动切到 `BLOCK` 或 `MANUAL`，不自动更换账号、设备、代理或身份来规避限制。

## 5. 插件协议（建议）

```ts
type Decision = "ALLOW" | "REVIEW" | "MANUAL" | "BLOCK";
type Capability = "publish" | "metrics" | "inbox" | "orders";

interface PlatformAdapter {
  platformId: string;
  capabilities: Capability[];
  checkConnection(accountId: string): Promise<{ authorized: boolean; reason?: string }>;
  publish?(job: ApprovedJob): Promise<{ externalId?: string; status: "published" | "failed" }>;
  fetchMetrics?(externalId: string): Promise<Record<string, number>>;
}

interface ApprovedJob {
  idempotencyKey: string;
  accountId: string;
  contentVariantId: string;
  policyDecisionId: string;
  approvedBy: string;
}
```

任务状态：`DRAFT → REVIEW → APPROVED → QUEUED → PUBLISHED / FAILED / MANUAL / BLOCKED`。要求幂等、错误可追踪、审核可追溯、最小权限授权；不允许自动化直接绕过预检。

## 6. 关键业务实体

`products`, `topics`, `sources`, `content_masters`, `content_variants`, `media_assets`, `accounts`, `account_capabilities`, `platform_policies`, `policy_decisions`, `publish_jobs`, `publish_receipts`, `campaigns`, `leads`, `consents`, `conversations`, `opportunities`, `orders`, `delivery_records`, `conversion_events`, `experiments`, `audit_logs`.

跨平台身份关联仅在客户主动确认或其他合法依据存在时进行；采集与保存数据遵循最小必要原则。

## 7. 试点与逐步扩展

**首批试点：** 4–6 个真实授权账号或频道，覆盖 X、Telegram、自有播客、小红书与闲鱼；其中无合规自动化接口的平台采用人工发布模式。

| 阶段 | 目标 | 验收 |
| --- | --- | --- |
| M0 架构与基座 | API、数据库、内容母稿、插件协议 | 可创建母稿与平台变体 |
| M1 内容闭环 | 情报 → 母稿 → 审核 → 发布任务 | 具备发布回执或人工结果回填 |
| M2 商业闭环 | CRM、来源参数、订单与交付 | 能追踪咨询到成交 |
| M3 14 天试点 | 选题与内容形式 A/B 实验 | 有效线索、单线索成本、投诉与违规状态 |
| M4 持续扩展 | 新平台插件、更多原创内容、广告合作 | 只有通过合规、质量和商业三项门槛才扩大 |

**北极星指标：** 可归因的有效客户贡献利润（而非发帖数、点赞数或账号数）。注意各平台指标可获得性不同，数据口径应标注来源和缺失情况。

## 8. 建议工程结构

```text
apps/
  web/                     # 统一运营工作台
  api/                     # 聚合 API 与权限
services/
  intelligence/
  content-studio/
  account-matrix/
  policy-engine/
  distribution/
  lead-service/
  delivery-service/
  analytics/
adapters/
  x/
  telegram/
  podcast/
  xiaohongshu/
  xianyu/
  manual/
packages/
  platform-sdk/
  event-contracts/
  shared-types/
infrastructure/
  compose/
  observability/
docs/
  architecture.md
```

## 9. 需要优先实现的工程约束

1. **平台能力声明**：每个适配器声明真实可用的 API、授权范围及人工回退方式。
2. **统一任务事件**：建立 `content.approved`、`publish.requested`、`publish.completed`、`lead.created`、`order.paid` 等事件。
3. **暂停开关**：按平台和账号级别停止待执行任务；已完成任务保留审计日志。
4. **原始来源和版权**：内容母稿保留出处、事实核验状态、使用许可。
5. **安全与隐私**：凭证加密、审计、权限控制、授权撤回与留存期。
6. **低成本优先**：先单体 API + Worker + PostgreSQL + Redis；业务验证后拆分服务。

---
维护建议：架构变动先更新本文件，再为对应模块创建独立 Issue；实现时对照模块职责和验收标准推进。
