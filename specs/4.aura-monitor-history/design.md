# AuraMonitor History & Trends 页面 — 技术设计

## 设计版本

| 日期       | 版本 | 说明     |
| ---------- | ---- | -------- |
| 2026-07-22 | v1   | 初始设计 |

## 项目架构

- 架构类型: Turborepo + pnpm workspace monorepo
- 涉及层: 前端（`apps/web` 路由 `routes/history.tsx` + 新增组件）

## 功能模块设计

### 模块 1: 趋势数据处理 (`lib/aura-monitor/trends.ts`)

- `filterTrendsByRange(trends: TrendPoint[], range: "24H" | "7D" | "30D")`：按时间范围截取 [[1.aura-monitor-shell]] 提供的 `mockTrends`
- `computeStats(trends: TrendPoint[])`：派生底部统计摘要
  - `maxPm25`：区间内 PM2.5 最大值
  - `avgHumidity`：区间内湿度均值
  - `tempStability`：以温度标准差的倒数近似表达（展示为 `±X.X°C`，标准差越小代表越稳定）
  - `ventilationScore`：`clamp(100 - (avgCo2 - 400) / 10, 0, 100)` 的启发式评分（CO2 均值越接近室外基线 400ppm，得分越高）—— 当前静态阶段的近似算法，非真实通风检测

### 模块 2: 顶部控制条 (`components/aura-monitor/history-controls.tsx`)

- 时间范围 Tab（24H/7D/30D，本地 state 驱动 `filterTrendsByRange`）
- Comparison Mode 开关：`ON`（默认）同时展示 Living Room / Bedroom 双线；`OFF` 时收起为全屋均值单线，让开关本身产生可感知效果

### 模块 3: PM2.5 趋势图 (`components/aura-monitor/pm25-trend-chart.tsx`)

- Recharts `LineChart`：X 轴时间戳，Y 轴 PM2.5；根据 Comparison Mode 渲染一条或两条 `Line`（`roomId === "living-room"` / `"bedroom"`，颜色对应状态色 token 中的 info/success 系）

### 模块 4: Smart Insights (`components/aura-monitor/smart-insights.tsx`)

- 三条洞察卡片，文案由 `trends.ts` 中的简单规则生成（如 CO2 峰值时段、湿度是否落在 40-60% 舒适区间、通风趋势相较上一时间段的变化方向），非自由文本硬编码，随所选时间范围联动更新

### 模块 5: CO2 长图 (`components/aura-monitor/co2-trend-chart.tsx`)

- Recharts `AreaChart`，X 轴时间戳，Y 轴 CO2，随时间范围切换联动

### 模块 6: 统计摘要 (`components/aura-monitor/stats-summary.tsx`)

- 四张卡片：Max PM2.5、Avg Humidity、Temp Stability、Ventilation Score，复用 `@air/ui/components/card`，数值等宽数字样式

### 模块 7: 页面组装 (`routes/history.tsx`)

- 本地 state：`range`（默认 `"24H"`）、`comparisonMode`（默认 `true`），通过 `filterTrendsByRange` 派生 `visibleTrends`，向下传递给各图表/统计组件，保持单一数据来源
- 顺序：`history-controls` → `pm25-trend-chart` + `smart-insights`（左右布局）→ `co2-trend-chart` → `stats-summary`

## 接口契约

不适用（纯前端消费本地 mock 数据，无 API 调用）。

## 数据模型

复用 [[1.aura-monitor-shell]] 定义的 `TrendPoint`。本 feature 新增派生类型：

```ts
// apps/web/src/lib/aura-monitor/trends.ts
type HistoryRange = "24H" | "7D" | "30D";

type HistoryStats = {
  maxPm25: number;
  avgHumidity: number;
  tempStability: number; // 标准差，展示时格式化为 ±X.X°C
  ventilationScore: number; // 0-100
};

type InsightItem = {
  id: string;
  title: string;
  description: string;
};
```

## 安全考虑

无额外安全风险（同 [[1.aura-monitor-shell]]：纯本地静态数据，无用户输入、无网络请求）。

## 技术决策

| 决策                     | 选项                              | 理由                                                             |
| ------------------------ | ---------------------------------- | ------------------------------------------------------------------ |
| 图表实现                  | Recharts `LineChart` + `AreaChart` | 复用 [[1.aura-monitor-shell]] 已引入依赖，双线对比与面积长图均是 Recharts 原生支持场景 |
| Ventilation Score 算法    | CO2 均值线性映射的启发式评分        | PRD 未定义真实算法，当前仅静态展示阶段，明确标注为近似值，避免误导为真实通风检测结果 |
| Comparison Mode 语义      | 开：双线对比／关：全屋均值单线      | 让开关产生可感知的真实交互效果，同时默认态满足 AC-002 的双线对比要求 |
