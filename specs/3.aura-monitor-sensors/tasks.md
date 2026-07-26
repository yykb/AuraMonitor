# AuraMonitor Sensors 页面 — 任务清单

## 任务版本

| 日期       | 版本 | 说明                                                                 |
| ---------- | ---- | -------------------------------------------------------------------- |
| 2026-07-22 | v1   | 初始任务                                                              |
| 2026-07-22 | v2   | 新增真实后端持久化 CRUD：数据库 schema、tRPC router、新增/编辑/删除表单与交互 |

## 项目信息

- 项目名: air
- 架构类型: Turborepo + pnpm workspace monorepo
- specs 路径: specs/3.aura-monitor-sensors/

## 任务列表

### 功能 1: 数据聚合

- [ ] T-001: 在 `apps/web/src/lib/aura-monitor/aggregate.ts` 追加 `getNetworkHealth(sensors)` ~20min `[CHANGED v2: sensors 参数类型改为从 packages/api 推断的 SensorNode]`

### 功能 2: 页面头部

- [ ] T-002: 实现 `sensors-header.tsx`（标题 + Filter + Sync All，占位 toast）~20min

### 功能 3: 传感器卡片网格

- [ ] T-003: 实现 `sensor-card.tsx`（名称/状态/电量/信号/最后同步时间/更多操作）~40min `[CHANGED v2: 更多操作新增“编辑”“删除”菜单项]`
- [ ] T-004: 离线状态视觉区分（边框/背景/透明度）~15min
- [ ] T-005: 实现 `sensor-grid.tsx`（网格布局 + Add New Node 虚线卡片）~20min `[CHANGED v2: 数据源改为 trpc.sensor.list.useQuery；Add New Node 点击打开新增表单]`

### 功能 4: Network Health

- [ ] T-006: 实现 `network-health.tsx`（覆盖健康度、说明、两个操作按钮）~30min `[CHANGED v2: 覆盖健康度数据源改为 trpc.sensor.list.useQuery]`
- [ ] T-007: 实现右下角浮动添加按钮 ~15min `[CHANGED v2: 点击打开新增表单，而非占位 toast]`

### 功能 5: 页面组装

- [ ] T-008: 在 `routes/sensors.tsx` 中组装 header/grid/network-health/浮动按钮 ~15min `[CHANGED v2: 页面级发起 trpc.sensor.list.useQuery 并向下传递，pending 态展示 skeleton]`

### 功能 6: 数据库与后端（新增）`[NEW v2]`

- [ ] T-010: [NEW] 新建 `packages/db/src/schema/sensor.ts`（`sensor_node` 表 + `room_id` 索引），在 `schema/index.ts` 导出，执行 `pnpm db:generate` 与 `pnpm db:migrate` ~35min
- [ ] T-011: [NEW] 编写数据库 seed 脚本，写入 4-6 条初始传感器记录（覆盖 online/offline、多档 signal）~20min
- [ ] T-012: [NEW] 新建 `packages/api/src/routers/sensor.ts`（zod 输入校验 + `list`/`create`/`update`/`delete`），在 `routers/index.ts` 挂载 `sensor` router ~45min

### 功能 7: 新增/编辑/删除交互（新增）`[NEW v2]`

- [ ] T-013: [NEW] 通过 `pnpm dlx shadcn add dialog alert-dialog` 为 `packages/ui` 添加缺失组件 ~10min
- [ ] T-014: [NEW] 实现 `sensor-form-dialog.tsx`（新增/编辑共用表单，`@tanstack/react-form` + zod 校验，提交后 `invalidate` 列表缓存）~50min
- [ ] T-015: [NEW] 实现删除二次确认（`alert-dialog` + `sensor.delete` mutation + 成功后 `invalidate` 列表缓存）~25min

### 集成与测试

- [ ] T-009: 联调验证：离线卡片视觉区分明显、Network Health 百分比与在线设备数一致、移动端网格不错位、新增/编辑/删除后数据持久化且刷新页面保留 ~25min `[CHANGED v2: 新增 CRUD 持久化验证]`

## 依赖关系

- T-010 是本 feature 后端工作的起点，T-011、T-012 依赖 T-010
- T-003、T-005、T-006 依赖 T-012（tRPC router 就绪后才能切换数据源）
- T-014 依赖 T-013（dialog 组件）与 T-012（create/update mutation）
- T-015 依赖 T-013（alert-dialog 组件）与 T-012（delete mutation）
- T-005、T-007 依赖 T-014（Add New Node/浮动按钮打开的表单）
- T-008 依赖 T-002、T-005、T-006、T-007
- T-009 依赖 T-008、T-014、T-015 全部完成

## 风险点

- 信号质量五档（max/excellent/good/weak/lost）到图标/文案的映射需要一份清晰的枚举表，避免视觉上区分度不够
- 浮动按钮与移动端顶部导航（[[1.aura-monitor-shell]]）叠加时需确认不遮挡关键内容
- `roomId` 是自由文本字段，非真实外键（[[1.aura-monitor-shell]] 的房间数据仍是 mock）：表单下拉的房间选项需要与 mock 房间名保持同步，否则可能出现"传感器所属房间"在 Overview 页面找不到对应房间的不一致 `[v2 新增]`
- 未做鉴权：`sensor` router 的写操作对局域网内任何访问者开放，与现有 `todoRouter` 风险等级一致，需在需求文档中明确告知用户这一权衡 `[v2 新增]`
