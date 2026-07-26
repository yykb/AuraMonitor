# AuraMonitor 导航与基础设施 — 任务清单（Part 2/2）

## 任务版本

| 日期       | 版本 | 说明                                                        |
| ---------- | ---- | ------------------------------------------------------------- |
| 2026-07-26 | v1   | 从 [[1.aura-monitor-shell]] 自动拆分而来（原 T-009~T-011），因该 feature 任务数（11）超过单 feature 上限（8） |

## 项目信息

- 项目名: air
- 架构类型: Turborepo + pnpm workspace monorepo
- specs 路径: specs/1.5.aura-monitor-shell-part2/
- 前置依赖: [[1.aura-monitor-shell]]（T-001~T-008）必须先完成

## 任务列表

### 功能 4: 导航 Shell（组装）

- [ ] T-009: 实现 `app-shell.tsx` 组合 `sidebar-nav`/`mobile-tab-nav` 两者 + `<Outlet />`，并在 `__root.tsx` 中替换原 `<Header />` ~20min

### 功能 5: 路由骨架

- [ ] T-010: 将 `routes/index.tsx` 改为 Overview 骨架容器；新建 `routes/history.tsx`、`routes/sensors.tsx` 骨架容器 ~20min

### 集成与测试

- [ ] T-011: 联调验证：三页面切换、当前项高亮正确、移动端导航不重叠、深色/浅色主题下状态色可见 ~15min

## 依赖关系

- T-009 依赖 T-007、T-008（[[1.aura-monitor-shell]] 中已完成）
- T-010 依赖 T-009
- T-011 依赖 T-001 至 T-010 全部完成（跨两个 feature 目录）

## 风险点

- 引入 `recharts` 增加 bundle 体积，本 feature 只安装依赖（[[1.aura-monitor-shell]] 的 T-002），实际图表渲染在 [[4.aura-monitor-history]] 中验证性能影响
- T-010 创建的 `history.tsx`/`sensors.tsx` 路由骨架是 [[3.aura-monitor-sensors]]、[[4.aura-monitor-history]] 的前置依赖，必须在这两个 feature 开始前完成
