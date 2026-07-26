# AuraMonitor 导航与基础设施 — 需求规格

## 概述

为 AuraMonitor（家庭空气环境监测系统）搭建 apps/web 的路由骨架、导航、mock 数据基础与图表依赖，作为 Overview / History / Sensors 三个功能页面的公共地基。本 feature 完成后，`apps/web` 的主体验从现有 todo/auth demo 切换为 AuraMonitor。

## 项目信息

- 项目名: air
- 架构类型: Turborepo + pnpm workspace monorepo（TypeScript）；本 feature 仅涉及前端层 `apps/web` + `packages/ui`

## 需求版本

| 日期       | 版本 | 说明                                                                 |
| ---------- | ---- | -------------------------------------------------------------------- |
| 2026-07-22 | v1   | 初始需求                                                              |
| 2026-07-22 | v2   | Sensor 数据改为真实后端持久化（见 [[3.aura-monitor-sensors]]），本 feature 不再提供 `SensorNode` mock 类型/数据 |

## 用户故事

- 作为家庭用户，我想要在左侧导航中看到 Overview / History / Sensors 三个入口，以便快速切换到我关心的信息。
- 作为移动端用户，我想要通过顶部三项切换导航访问三个页面，以便在手机上使用。
- 作为开发者，我想要有统一的 mock 数据类型和状态色规范，以便后续三个页面开发时保持一致。

## 功能需求

1. [F-001] 移除现有 todos、login、`_auth/dashboard` 演示路由与其导航入口，AuraMonitor 成为 `apps/web` 的主体验（原需求文档 Out of Scope：无需用户账户体系）
2. [F-002] 提供桌面端左侧导航，包含 Overview、History、Sensors 三项，当前选中页面需要清晰高亮
3. [F-003] 提供移动端顶部三项切换导航，切换后内容不发生明显重叠
4. [F-004] 应用不依赖长滚动展示多个主页面 —— 三个主页面各自独立路由，而非同一页面内滚动切换
5. [F-005] 定义 mock 数据类型 `RoomMetric`、`TrendPoint`，字段对齐 PRD §7，供 Overview、History 页面共用。`SensorNode` 类型改由 [[3.aura-monitor-sensors]] 在后端（`packages/db` schema + tRPC router 推断类型）定义，本 feature 不再提供其 mock 版本 `[v2 调整]`
6. [F-006] 提供覆盖多房间、多时间点的静态 mock 数据集（`RoomMetric[]`、`TrendPoint[]`），供 Overview、History 页面直接消费 `[v2 调整: 移除 SensorNode mock 数据集]`
7. [F-007] 引入 Recharts 作为图表依赖（供 History 页面折线图/对比图使用）
8. [F-008] 定义统一状态色 token：绿色（健康/在线/安全）、蓝色（技术指标/对比/普通信息）、黄色（注意/轻度异常）、红色（离线/严重异常）

## 非功能需求

- 性能: 路由切换不应引入明显白屏或布局抖动
- 兼容性: 桌面宽度下与设计稿信息结构一致；移动端导航可用、不重叠（PRD §9 验收标准）
- 一致性: 数据卡片使用等宽数字样式，避免数值变化导致跳动（PRD §8）

## 验收标准

- [ ] [AC-001] 访问 `/` 直接进入 Overview 页面内容
- [ ] [AC-002] 左侧导航三项可点击切换，当前项有明确高亮态
- [ ] [AC-003] 移动端顶部导航三项可用，切换后无内容重叠
- [ ] [AC-004] 原 todos / login / dashboard 路由与相关导航入口不再出现
- [ ] [AC-005] `RoomMetric`/`TrendPoint` 类型定义与 PRD §7 字段一致，可被其他 feature 直接 import（`SensorNode` 类型验收标准见 [[3.aura-monitor-sensors]]）`[v2 调整]`
- [ ] [AC-006] `recharts` 已加入依赖并可在 `apps/web` 中正常 import 使用
- [ ] [AC-007] 状态色 token 在浅色/深色主题下均可用（项目默认 `defaultTheme="dark"`）

## 依赖

- `recharts`（新增第三方依赖，供本 feature 及 [[4.aura-monitor-history]] 使用）
- 复用现有 `@air/ui`（TailwindCSS v4 + shadcn/ui 原语）与 `next-themes`

## 开放问题

无（落地位置与图表库选型已在生成 specs 前与用户确认：复用 apps/web 并替换现有首页/导航；图表库选用 Recharts）。
