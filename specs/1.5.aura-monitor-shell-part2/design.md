# AuraMonitor 导航与基础设施 — 技术设计

## 设计版本

| 日期       | 版本 | 说明                                                                       |
| ---------- | ---- | ---------------------------------------------------------------------------- |
| 2026-07-22 | v1   | 初始设计                                                                    |
| 2026-07-22 | v2   | `SensorNode` 改为真实后端持久化，所有权转移到 [[3.aura-monitor-sensors]]；本 feature 只保留 `RoomMetric`/`TrendPoint` mock |

## 项目架构

- 架构类型: Turborepo + pnpm workspace monorepo
- 涉及层: 前端（`apps/web` 路由与组件、`packages/ui` 全局样式）。不涉及后端/数据库层 —— PRD 明确排除真实 API 与账户体系。

## 设计决策：旧 demo 的处理范围

遵循用户确认的「复用 apps/web，替换现有首页/导航」：

- **删除**：`apps/web/src/routes/todos.tsx`、`login.tsx`、`_auth/route.tsx`、`_auth/dashboard.tsx`、`components/sign-in-form.tsx`、`sign-up-form.tsx`、`user-menu.tsx`，以及 `header.tsx` 中对它们的引用
- **保留不动**：`apps/web/src/utils/trpc.ts`、`src/main.tsx` 中的 tRPC/QueryClient 初始化（`RouterAppContext` 仍由 `__root.tsx` 使用，删除会破坏路由类型），以及后端 `packages/api`、`packages/auth`、`packages/db`（对应 [[backend-api]]、[[database]] 规则约束的模块保持完整，仅是本 feature 不使用）
- `src/lib/auth-client.ts` 一并删除（仅被登录/注册表单引用，删除后无死引用）

## 功能模块设计

### 模块 1: 路由骨架

- `apps/web/src/routes/index.tsx` 改造为 Overview 页面入口（本 feature 只搭建骨架容器，具体内容由 [[2.aura-monitor-overview]] 实现）
- 新增 `apps/web/src/routes/history.tsx`、`apps/web/src/routes/sensors.tsx`（骨架容器，内容分别由 [[4.aura-monitor-history]]、[[3.aura-monitor-sensors]] 实现）
- 沿用 TanStack Router 文件式路由约定（见 [[frontend]]），不引入嵌套 `_auth` 分组

### 模块 2: 导航 Shell

- 新增 `apps/web/src/components/aura-monitor/nav-items.ts`：导出 `{ to, label, icon }[]`（Overview / History / Sensors），供桌面与移动导航共用同一份数据源
- 新增 `apps/web/src/components/aura-monitor/sidebar-nav.tsx`：桌面端左侧导航，使用 TanStack Router `Link` 的 `activeProps` 实现高亮态；`hidden md:flex` 控制断点显隐
- 新增 `apps/web/src/components/aura-monitor/mobile-tab-nav.tsx`：移动端顶部三项导航，`flex md:hidden`，避免与页面内容重叠（`sticky top-0` + 内容区 `pt-[高度]`）
- 新增 `apps/web/src/components/aura-monitor/app-shell.tsx`：组合桌面 `sidebar-nav` + 移动 `mobile-tab-nav` + `<Outlet />` 容器，替换 `__root.tsx` 中原有的 `<Header />`
- `__root.tsx` 的 `ThemeProvider`、`Toaster`、`TanStackRouterDevtools`、`ReactQueryDevtools` 保持不变，只替换 `<Header />` 为 `<AppShell />`

### 模块 3: Mock 数据与类型

- 新增 `apps/web/src/lib/aura-monitor/types.ts`：按 PRD §7 定义 `RoomMetric`、`TrendPoint`（字段与类型逐一对齐，不做额外增删）。`SensorNode` **不在此定义** —— 自 v2 起为真实持久化数据，类型来源改为 [[3.aura-monitor-sensors]] 中 `packages/db` 的 Drizzle schema 推断类型（`InferSelectModel`），Sensors 页面通过 tRPC 输出类型消费，不再手写重复类型 `[v2 调整]`
- 新增 `apps/web/src/lib/aura-monitor/mock-data.ts`：导出 `mockRooms: RoomMetric[]`（覆盖 excellent/good/warning/critical 至少各一条）、`mockTrends: TrendPoint[]`（至少覆盖 Living Room 与 Bedroom 两个 `roomId`，时间跨度足以支撑 24H/7D/30D 三种范围的后续筛选）。`[v2 调整: 移除 mockSensors，传感器种子数据改由数据库 seed 提供，见 [[3.aura-monitor-sensors]]]`
- 数据为纯静态常量导出，不做异步/网络模拟（PRD 当前版本对 Overview/History 仍要求如此；Sensors 已转为真实数据）

### 模块 4: 状态色 Token

- 在 `packages/ui/src/styles/globals.css` 新增语义化 CSS 变量：`--color-status-success`（绿）、`--color-status-info`（蓝）、`--color-status-warning`（黄）、`--color-status-critical`（红），并提供浅色/深色两套取值
- 三个页面通过 Tailwind 任意值或 `cn()` 组合引用这些变量，不在各页面组件内硬编码色值

## 接口契约

不适用（本 feature 不涉及 API/RPC，仅消费本地静态 mock 数据）。

## 数据模型

```ts
// apps/web/src/lib/aura-monitor/types.ts
type RoomMetric = {
  roomId: string;
  name: string;
  aqi: number;
  pm25: number;
  co2: number;
  temperature: number;
  humidity: number;
  status: "excellent" | "good" | "warning" | "critical";
  updatedAt: string;
};

type TrendPoint = {
  timestamp: string;
  roomId: string;
  pm25: number;
  co2: number;
  temperature: number;
  humidity: number;
};
```

`SensorNode` 的类型与表结构定义见 [[3.aura-monitor-sensors]]（`packages/db/src/schema/sensor.ts`）。`[v2]`

## 安全考虑

- 无用户输入、无真实网络请求，不涉及 [[security]] 中密钥/认证相关风险
- 删除 auth 相关前端文件时，确认 `packages/auth`、`packages/api` 后端能力不被破坏（仅前端不再引用，后端包保持可编译）
- Sensor CRUD 的安全考虑见 [[3.aura-monitor-sensors]]（`[v2]`）

## 技术决策

| 决策           | 选项                          | 理由                                                                 |
| -------------- | ----------------------------- | -------------------------------------------------------------------- |
| 图表库         | Recharts                      | React 生态最常用，与 shadcn/ui 官方 chart 组件同源，后续可下沉到 `packages/ui` 复用 |
| 旧 demo 处理   | 删除前端文件，后端包保留      | PRD 排除账户体系，但删除后端包属于超出本次 PRD 范围的破坏性操作，风险不对等 |
| Mock 数据位置  | `apps/web/src/lib/aura-monitor/` | 仅 `apps/web` 消费，不满足下沉到 `packages/ui` 的跨应用复用门槛（见 [[frontend]]） |
| 导航实现方式   | 自建 `sidebar-nav`/`mobile-tab-nav` 组件 | `packages/ui` 现有组件集中在 chat/表单场景，无现成侧边导航原语，需求也偏 app 专属 |
| `SensorNode` 数据所有权 `[v2]` | 转移给 [[3.aura-monitor-sensors]]（真实后端） | 避免 mock 类型与真实持久化类型并存导致的重复定义与不一致风险 |
