# AuraMonitor History & Trends 页面 — 需求规格

## 概述

实现 AuraMonitor 的 History & Trends 页面：通过历史趋势帮助用户理解 PM2.5、CO2、温湿度等指标变化规律。依赖 [[1.aura-monitor-shell]] 提供的导航骨架、mock 数据与 Recharts 依赖。

## 项目信息

- 项目名: air
- 架构类型: Turborepo + pnpm workspace monorepo；本 feature 仅涉及 `apps/web` 前端层

## 需求版本

| 日期       | 版本 | 说明     |
| ---------- | ---- | -------- |
| 2026-07-22 | v1   | 初始需求 |

## 用户故事

- 作为家庭用户，我想要切换 24H/7D/30D 时间范围查看趋势，以便按不同粒度分析空气质量。
- 作为家庭用户，我想要对比 Living Room 与 Bedroom 的 PM2.5 趋势，以便判断哪个房间需要优化通风。
- 作为家庭用户，我想要看到 Smart Insights 洞察文案，以便快速获得可执行建议。
- 作为家庭用户，我想要看到底部统计摘要，以便了解本时间段的关键指标概况。

## 功能需求

1. [F-001] 页面标题为 "History & Trends"
2. [F-002] 顶部提供时间范围切换：24H / 7D / 30D
3. [F-003] 顶部提供 Comparison Mode 操作
4. [F-004] 主图展示 PM2.5 趋势，支持 Living Room 与 Bedroom 至少两个空间维度对比
5. [F-005] 右侧展示 Smart Insights，至少包含：通风趋势洞察、CO2 峰值洞察、湿度舒适度洞察
6. [F-006] 下方展示 CO2 Levels 长图
7. [F-007] 页面底部展示统计摘要：Max PM2.5、Avg Humidity、Temp Stability、Ventilation Score

## 非功能需求

- 性能: 切换时间范围/Comparison Mode 时图表重渲染不应出现明显卡顿（mock 数据量可控）
- 一致性: 统计摘要数值使用等宽数字样式；状态色遵循 [[1.aura-monitor-shell]] 定义的 token
- 交互: Comparison Mode 在当前静态阶段控制图表是否同时展示双房间对比线（PRD Out of Scope 未要求接入真实数据，但交互本身需真实可用）

## 验收标准

- [ ] [AC-001] 页面标题、24H/7D/30D 切换、Comparison Mode 操作均正确展示且可交互
- [ ] [AC-002] PM2.5 趋势图支持 Living Room / Bedroom 双线对比
- [ ] [AC-003] Smart Insights 展示至少三类洞察文案
- [ ] [AC-004] CO2 Levels 长图正确展示
- [ ] [AC-005] 底部统计摘要包含 Max PM2.5、Avg Humidity、Temp Stability、Ventilation Score 四项（对齐 PRD §9 验收标准）
- [ ] [AC-006] 切换时间范围后，图表与统计摘要数据同步更新

## 依赖

- [[1.aura-monitor-shell]]：导航骨架、`TrendPoint` 类型与 mock 数据、Recharts 依赖、状态色 token

## 开放问题

无。
