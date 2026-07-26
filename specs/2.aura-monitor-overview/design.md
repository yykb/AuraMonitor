# AuraMonitor Overview 页面 — 技术设计

## 设计版本

| 日期       | 版本 | 说明     |
| ---------- | ---- | -------- |
| 2026-07-22 | v1   | 初始设计 |

## 项目架构

- 架构类型: Turborepo + pnpm workspace monorepo
- 涉及层: 前端（`apps/web` 路由 `routes/index.tsx` + 新增组件）

## 功能模块设计

### 模块 1: 全屋数据聚合

- 新增 `apps/web/src/lib/aura-monitor/aggregate.ts`：
  - `getHomeAqi(rooms: RoomMetric[])`：取 `rooms` 中 AQI 最差（数值最高）的房间作为全屋 AQI 与状态 —— 安全优先（product 目标是让用户快速判断"是否安全"，取最差值比取平均值更不会掩盖问题）
  - `deriveAlerts(rooms: RoomMetric[])`：将 `status === "critical"` 映射为"注意/预警"，`"warning"` 映射为"普通提醒"，若无异常房间则生成一条"正常状态"提示
  - `getKeyMetrics(rooms: RoomMetric[])`：对 PM2.5/CO2/温度/湿度分别取全屋均值，用于关键指标卡展示

### 模块 2: AQI 主展示 (`components/aura-monitor/aqi-hero.tsx`)

- 使用 Recharts `RadialBarChart` 渲染环形仪表（复用 [[1.aura-monitor-shell]] 已引入的 `recharts` 依赖，不再新增图表库）
- 展示 AQI 数值（等宽数字样式，`tabular-nums`）与状态文案（对应绿/蓝/黄/红 token）
- 与右侧总体概述（`overview-summary.tsx`）在同一行内左右布局，遵循 [[frontend]] 的 className 组织规范

### 模块 3: 告警列表 (`components/aura-monitor/alerts-list.tsx`)

- 消费 `deriveAlerts()` 结果，按状态渲染不同视觉（图标+背景色对应 warning/critical/normal）
- 置于页面顶部右侧，与 AQI 主展示同一视觉区域

### 模块 4: 关键指标卡 (`components/aura-monitor/key-metrics.tsx`)

- 四张卡片（PM2.5/CO2/温度/湿度），复用 `@air/ui/components/card`
- 数值使用等宽数字样式

### 模块 5: 房间卡片列表 (`components/aura-monitor/room-cards.tsx`)

- 基于 `mockRooms` 渲染网格，每卡片包含房间名称、状态标签（复用状态色 token）、温度、湿度
- 使用 CSS Grid（`grid-cols-1 sm:grid-cols-2 lg:grid-cols-3`），非表格布局

### 模块 6: 页面组装 (`routes/index.tsx`)

- 按 PRD §6.2 顺序组装：顶部（AQI 主展示 + 概述 | 告警列表）→ 关键指标卡 → 房间卡片
- 所有数据来自 [[1.aura-monitor-shell]] 提供的 `mockRooms`，通过 `aggregate.ts` 派生展示数据，不在组件内直接写业务计算逻辑

## 接口契约

不适用（纯前端消费本地 mock 数据，无 API 调用）。

## 数据模型

复用 [[1.aura-monitor-shell]] 定义的 `RoomMetric`。本 feature 新增派生类型：

```ts
// apps/web/src/lib/aura-monitor/aggregate.ts
type AlertItem = {
  id: string;
  level: "critical" | "warning" | "normal";
  roomName?: string;
  message: string;
};

type KeyMetrics = {
  pm25: number;
  co2: number;
  temperature: number;
  humidity: number;
};
```

## 安全考虑

无额外安全风险（同 [[1.aura-monitor-shell]]：纯本地静态数据，无用户输入、无网络请求）。

## 技术决策

| 决策                 | 选项                         | 理由                                                             |
| -------------------- | ---------------------------- | ------------------------------------------------------------------ |
| AQI 仪表实现          | Recharts `RadialBarChart`    | 复用已引入依赖，避免为单个环形图再引入新库                        |
| 全屋 AQI 聚合方式     | 取房间最差值（非平均值）      | 产品目标是"快速判断是否安全"，平均值会掩盖单一房间的严重异常       |
| 告警来源              | 从房间 status 派生，非独立数据源 | PRD 未定义独立告警数据结构，复用 `RoomMetric.status` 更符合当前静态 mock 阶段范围 |
