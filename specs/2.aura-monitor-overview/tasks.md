# AuraMonitor Overview 页面 — 任务清单

## 任务版本

| 日期       | 版本 | 说明     |
| ---------- | ---- | -------- |
| 2026-07-22 | v1   | 初始任务 |

## 项目信息

- 项目名: air
- 架构类型: Turborepo + pnpm workspace monorepo
- specs 路径: specs/2.aura-monitor-overview/

## 任务列表

### 功能 1: 数据聚合

- [ ] T-001: 新建 `apps/web/src/lib/aura-monitor/aggregate.ts`，实现 `getHomeAqi`/`deriveAlerts`/`getKeyMetrics` ~30min

### 功能 2: AQI 主展示与概述

- [ ] T-002: 实现 `aqi-hero.tsx`（Recharts RadialBarChart + AQI 数值 + 状态文案）~40min
- [ ] T-003: 实现 `overview-summary.tsx`（总体概述文案区块）~15min

### 功能 3: 告警列表

- [ ] T-004: 实现 `alerts-list.tsx`，区分三种状态视觉 ~30min

### 功能 4: 关键指标与房间卡片

- [ ] T-005: 实现 `key-metrics.tsx`（PM2.5/CO2/温度/湿度四张卡片）~20min
- [ ] T-006: 实现 `room-cards.tsx`（房间网格，含状态标签）~30min

### 功能 5: 页面组装

- [ ] T-007: 在 `routes/index.tsx` 中按 PRD §6.2 顺序组装以上模块 ~20min

### 集成与测试

- [ ] T-008: 联调验证：AQI 主展示与最差房间联动、告警状态正确映射、关键指标数值等宽不跳动、房间卡片异常态可辨识 ~15min

## 依赖关系

- T-002、T-003、T-004、T-005 依赖 T-001（数据聚合）
- T-007 依赖 T-002 至 T-006 全部完成
- T-008 依赖 T-007

## 风险点

- Recharts `RadialBarChart` 在小尺寸下文字与环形可能重叠，需要联调验证响应式表现
- 全屋 AQI"取最差值"的聚合口径如后续接入真实数据可能需要产品重新确认（当前基于本 feature 的技术决策）
