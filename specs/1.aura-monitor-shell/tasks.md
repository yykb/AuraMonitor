# AuraMonitor 导航与基础设施 — 任务清单（Part 1/2）

## 任务版本

| 日期       | 版本 | 说明                                                        |
| ---------- | ---- | ------------------------------------------------------------- |
| 2026-07-22 | v1   | 初始任务                                                     |
| 2026-07-22 | v2   | T-004/T-005 范围收窄为 `RoomMetric`/`TrendPoint`（`SensorNode` 移至 [[3.aura-monitor-sensors]]） |
| 2026-07-26 | v3   | 任务数（11）超过单 feature 上限（8），自动拆分：T-009~T-011 移至 [[1.5.aura-monitor-shell-part2]] |

## 项目信息

- 项目名: air
- 架构类型: Turborepo + pnpm workspace monorepo
- specs 路径: specs/1.aura-monitor-shell/

## 任务列表

### 功能 1: 清理旧 demo

- [ ] T-001: 删除 `apps/web/src/routes/todos.tsx`、`login.tsx`、`_auth/route.tsx`、`_auth/dashboard.tsx`、`components/sign-in-form.tsx`、`sign-up-form.tsx`、`user-menu.tsx`、`lib/auth-client.ts`，并清理 `header.tsx` 中对它们的引用 ~20min

### 功能 2: 依赖与基础样式

- [ ] T-002: 在 `apps/web/package.json` 添加 `recharts` 依赖并执行 `pnpm install` ~10min
- [ ] T-003: 在 `packages/ui/src/styles/globals.css` 新增状态色 CSS 变量（success/info/warning/critical，浅/深色两套值）~15min

### 功能 3: Mock 数据基础

- [ ] T-004: 新建 `apps/web/src/lib/aura-monitor/types.ts`，定义 `RoomMetric`/`TrendPoint`（对齐 PRD §7）~15min `[CHANGED v2: 移除 SensorNode]`
- [ ] T-005: 新建 `apps/web/src/lib/aura-monitor/mock-data.ts`，编写覆盖多状态/多房间/多时间点的静态数据集（仅 `mockRooms`/`mockTrends`）~25min `[CHANGED v2: 移除 mockSensors]`

### 功能 4: 导航 Shell（组件）

- [ ] T-006: 新建 `apps/web/src/components/aura-monitor/nav-items.ts`（Overview/History/Sensors 导航数据源）~10min
- [ ] T-007: 实现 `sidebar-nav.tsx`（桌面左侧导航，含高亮态）~30min
- [ ] T-008: 实现 `mobile-tab-nav.tsx`（移动端顶部三项导航，`sticky` 防重叠）~30min

> T-009（组装 app-shell）及后续任务见 [[1.5.aura-monitor-shell-part2]]

## 依赖关系

- T-007、T-008 依赖 T-003（状态色）与 T-006（导航数据源）

## 风险点

- 删除 `_auth`、`auth-client.ts` 后需确认 `apps/web` 无残留 import，否则 `check-types` 会失败
- `sticky` 移动导航需要与页面内容 padding 联调，避免不同页面内容高度不一致导致的遮挡
