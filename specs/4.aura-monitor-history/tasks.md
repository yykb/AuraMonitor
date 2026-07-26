# AuraMonitor History & Trends 页面 — 任务清单

## 任务版本

| 日期       | 版本 | 说明     |
| ---------- | ---- | -------- |
| 2026-07-22 | v1   | 初始任务 |

## 项目信息

- 项目名: air
- 架构类型: Turborepo + pnpm workspace monorepo
- specs 路径: specs/4.aura-monitor-history/

## 任务列表

### 功能 1: 趋势数据处理

- [ ] T-001: 新建 `apps/web/src/lib/aura-monitor/trends.ts`，实现 `filterTrendsByRange` ~20min
- [ ] T-002: 实现 `computeStats`（maxPm25/avgHumidity/tempStability/ventilationScore）~30min
- [ ] T-003: 实现 Smart Insights 文案生成规则 ~30min

### 功能 2: 顶部控制条

- [ ] T-004: 实现 `history-controls.tsx`（24H/7D/30D Tab + Comparison Mode 开关）~30min

### 功能 3: 图表

- [ ] T-005: 实现 `pm25-trend-chart.tsx`（Recharts LineChart，支持单/双线切换）~40min
- [ ] T-006: 实现 `co2-trend-chart.tsx`（Recharts AreaChart 长图）~30min

### 功能 4: Smart Insights 与统计摘要

- [ ] T-007: 实现 `smart-insights.tsx`（三条洞察卡片）~25min
- [ ] T-008: 实现 `stats-summary.tsx`（四张统计卡片，等宽数字）~20min

### 功能 5: 页面组装

- [ ] T-009: 在 `routes/history.tsx` 中用本地 state 串联 range/comparisonMode，组装全部模块 ~25min

### 集成与测试

- [ ] T-010: 联调验证：切换时间范围后图表与统计摘要同步更新、Comparison Mode 切换效果正确、图表在移动端不溢出 ~20min

## 依赖关系

- T-002、T-003 依赖 T-001
- T-005 依赖 T-001、T-004（comparisonMode 状态）
- T-006 依赖 T-001
- T-007 依赖 T-003
- T-008 依赖 T-002
- T-009 依赖 T-004 至 T-008 全部完成
- T-010 依赖 T-009

## 风险点

- `tempStability`/`ventilationScore` 是当前阶段的启发式近似值，接入真实数据后算法很可能需要产品重新定义，实现时应集中在 `trends.ts` 单一位置便于替换
- Recharts 双图表 + 响应式布局在小屏幕上可能出现横向溢出，需要联调验证 `overflow-x` 处理
- mock 数据时间跨度（来自 [[1.aura-monitor-shell]]）如果 30D 粒度过粗，会导致 Smart Insights 文案缺乏区分度，需要在 T-003 联调时回头检查
