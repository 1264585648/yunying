# Yunying · Growth OS

面向国内外内容平台的 AI 内容矩阵与获客运营工作台（架构设计阶段）。

> 核心理念：热点情报 → 内容母稿 → 平台适配 → 账号矩阵 → 规则预检 → 授权分发 → 线索与交易 → 数据反馈。

## 系统架构

**[查看完整架构图、模块职责及 MVP 计划](docs/architecture.md)**

本项目采用「统一主控 + 独立平台适配器 + 可替换开源能力」模式。第一批规划平台：X、Telegram、个人播客、闲鱼、小红书，后续扩展 YouTube、B 站、抖音、知乎等。

## 核心模块

| 模块 | 职责 |
| --- | --- |
| 情报引擎 Intelligence | 公开授权数据、RSS、趋势检测、选题评分 |
| 内容工厂 Content Studio | 内容母稿、事实核验、跨平台原创改编、素材审核 |
| 账号矩阵 Account Matrix | 平台账号、角色定位、授权状态、实验分组 |
| 风险与策略引擎 Policy Engine | 平台规则、版权、重复度、权限、暂停条件 |
| 分发器 Distribution | 审核、排期、任务队列、幂等、回执、人工发布 |
| 平台插件 Platform Adapters | X / Telegram / Podcast / XHS / Xianyu 等 |
| CRM 与转化 Revenue | 咨询、线索、商机、订单、交付、售后复购 |
| 数据与实验 Analytics | 渠道归因、内容质量、A/B 实验、ROI |

## 开源借鉴

- [Postiz](https://github.com/gitroomhq/postiz-app)：社交内容发布与排期
- [Activepieces](https://github.com/activepieces/activepieces)：自动化工作流
- [Twenty](https://github.com/twentyhq/twenty)：CRM 数据与业务流程
- [RSSHub](https://github.com/DIYgod/RSSHub)：RSS 内容来源

这些项目作为选型与接口设计参考；尚未集成，许可证与平台 API 适用性应在实施前审查。

## 原则

- 首批 4–6 个真实授权账号/频道小规模试点，依据有效线索及合规指标扩张。
- 不以群发骚扰、账号轮换、伪装设备、绕过平台检测作为运营能力。
- 无官方授权接口的平台，以草稿生成和人工发布工作流为基础能力。
- 第三方账号令牌、客户数据、订单信息应加密与最小权限处理。

## 当前状态

当前仓库为架构初始化，**文档是目标设计，不代表功能已实现**。
