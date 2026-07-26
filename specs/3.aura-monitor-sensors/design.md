# AuraMonitor Sensors 页面 — 技术设计

## 设计版本

| 日期       | 版本 | 说明                                                                                   |
| ---------- | ---- | ---------------------------------------------------------------------------------------- |
| 2026-07-22 | v1   | 初始设计                                                                                |
| 2026-07-22 | v2   | 新增 `packages/db` schema + `packages/api` tRPC router，实现传感器真实持久化 CRUD；页面数据源从 mock 切换为 tRPC |

## 项目架构

- 架构类型: Turborepo + pnpm workspace monorepo
- 涉及层: 前端（`apps/web` 路由 `routes/sensors.tsx` + 新增组件）、后端（`packages/api` tRPC router）、数据库（`packages/db` Drizzle schema）`[v2: 新增后端+数据库层]`

## 功能模块设计

### 模块 0: 数据库 Schema (`packages/db/src/schema/sensor.ts`) `[v2 新增]`

遵循 [[database]] 规则中的既有约定（参考 `schema/todo.ts`、`schema/auth.ts`）：

- 表名 `sensor_node`，字段 snake_case，TS 侧 camelCase
- `id`: `text("id").primaryKey()`，应用层用 `crypto.randomUUID()` 生成（与 `todo` 的自增 `serial` 不同，因为节点常用于外部引用，字符串 id 更稳妥，风格上与 `auth.ts` 的 `user.id` 一致）
- `name`: `text("name").notNull()`
- `roomId`: `text("room_id").notNull()`（关联 [[1.aura-monitor-shell]] mock 房间数据的 `roomId` 字符串，非真实外键 —— 房间数据仍是 mock，见下方"技术决策"）
- `battery`: `integer("battery").notNull()`
- `signal`: `text("signal").notNull()`（应用层用 zod enum 约束 `"max" | "excellent" | "good" | "weak" | "lost"`，不建 DB 层 enum，风格与现有 schema 一致）
- `state`: `text("state").notNull()`（zod enum `"online" | "offline"`）
- `lastSyncAt`: `timestamp("last_sync_at").notNull()`
- `createdAt` / `updatedAt`：沿用项目既有的 `defaultNow()` / `$onUpdate(() => new Date())` 约定
- 索引：`index("sensor_node_room_id_idx").on(table.roomId)`（按房间筛选场景）
- 在 `packages/db/src/schema/index.ts` 追加导出
- 通过 `pnpm db:generate` 生成 migration，`pnpm db:migrate` 应用（见 [[database]]）
- 提供 seed 脚本（`packages/db/src/seed.ts` 或复用现有初始化方式）写入 4-6 条初始记录，替代原先 [[1.aura-monitor-shell]] 中的 `mockSensors` 静态数组

### 模块 1: tRPC Router (`packages/api/src/routers/sensor.ts`) `[v2 新增]`

遵循 [[backend-api]] 规则中的既有约定（参考 `routers/todo.ts`）：

```ts
export const sensorRouter = router({
  list: publicProcedure.query(() => db.select().from(sensorNode)),
  create: publicProcedure.input(sensorCreateSchema).mutation(async ({ input }) => {
    return db.insert(sensorNode).values({ id: crypto.randomUUID(), ...input, lastSyncAt: new Date() });
  }),
  update: publicProcedure.input(sensorUpdateSchema).mutation(async ({ input }) => {
    const { id, ...changes } = input;
    return db.update(sensorNode).set(changes).where(eq(sensorNode.id, id));
  }),
  delete: publicProcedure.input(z.object({ id: z.string() })).mutation(async ({ input }) => {
    return db.delete(sensorNode).where(eq(sensorNode.id, input.id));
  }),
});
```

- 使用 `publicProcedure`（不做鉴权），与现有 `todoRouter` 一致 —— PRD Out of Scope 明确排除账户体系
- `sensorCreateSchema`/`sensorUpdateSchema` 用 zod 定义，`signal`/`state` 用 `z.enum([...])` 约束，输入校验在 procedure 层完成（见 [[backend-api]]）
- 在 `packages/api/src/routers/index.ts` 的 `appRouter` 中挂载 `sensor: sensorRouter`

### 模块 2: 页面头部 (`components/aura-monitor/sensors-header.tsx`)

- 标题 "Sensor Management" + `Filter`、`Sync All` 两个按钮（复用 `@air/ui/components/button`）
- 保持 v1 设计：点击触发 `sonner` `toast.info(...)` 占位反馈，不实现真实过滤/同步逻辑（PRD Out of Scope，未变更）

### 模块 3: 传感器卡片网格 (`components/aura-monitor/sensor-card.tsx` + `sensor-grid.tsx`)

- `sensor-card.tsx`：单张卡片，展示设备名称、状态徽标（在线绿色/离线红色，复用状态色 token）、电量（带图标 + 百分比，等宽数字）、信号质量（`signal` 映射为信号强度图标，5 档）、最后同步时间（相对时间格式化）、更多操作入口
- 更多操作入口（`@air/ui/components/dropdown-menu`）新增"编辑""删除"两项 `[v2 新增]`：
  - 编辑 → 打开 `sensor-form-dialog.tsx`，预填当前数据，提交调用 `sensor.update` mutation
  - 删除 → 打开 `@air/ui/components/alert-dialog`（需新增，见模块 5），确认后调用 `sensor.delete` mutation
- 离线状态：卡片边框/背景使用 critical 色调 + 降低整体不透明度（未变更）
- `sensor-grid.tsx`：数据源从 `mockSensors` 改为 `trpc.sensor.list.useQuery()` 的返回值 `[v2 调整]`；网格末尾 "Add New Node" 虚线卡片点击后打开 `sensor-form-dialog.tsx`（新增模式）`[v2 调整: 由占位 toast 改为真实表单]`

### 模块 4: 新增/编辑表单 (`components/aura-monitor/sensor-form-dialog.tsx`) `[v2 新增]`

- 基于 `@air/ui/components/dialog`（新增组件，见模块 5）+ `@tanstack/react-form` + zod（与 `sign-in-form.tsx` 一致的表单模式，见 [[frontend]]）
- 字段：名称、所属房间（下拉，选项来自 [[1.aura-monitor-shell]] 的 `mockRooms` 房间名，因为房间数据仍是 mock）、初始电量、初始信号（下拉五档）、初始在线状态（开关）
- 复用同一组件承载"新增"与"编辑"两种模式（`mode: "create" | "edit"`，`edit` 模式下预填 `defaultValues` 并调用 `sensor.update`）
- 提交成功后：`toast.success(...)`、关闭弹层、`utils.sensor.list.invalidate()` 使列表缓存失效并重新拉取

### 模块 5: 新增 UI 组件 `[v2 新增]`

- `packages/ui` 当前无 `dialog`、`alert-dialog` 组件，需通过 `pnpm dlx shadcn add dialog alert-dialog`（项目已有 `components.json`，`style: base-lyra`）添加到 `packages/ui/src/components/`
- `dialog.tsx` 用于新增/编辑表单容器；`alert-dialog.tsx` 用于删除二次确认

### 模块 6: Network Health 模块 (`components/aura-monitor/network-health.tsx`)

- 覆盖健康度百分比：数据源从 `mockSensors` 改为 `trpc.sensor.list.useQuery()` 的返回值 `[v2 调整]`，计算逻辑不变（在线设备数 / 总设备数），封装为 `lib/aura-monitor/aggregate.ts` 中的 `getNetworkHealth(sensors: SensorNode[])`（`SensorNode` 类型改为从 `packages/api` 的 `AppRouter` 推断，见数据模型）
- 展示覆盖说明文案、"View Coverage Map"/"Download Report" 占位交互（未变更）
- 右下角浮动添加按钮：与 "Add New Node" 卡片一样打开 `sensor-form-dialog.tsx`（新增模式）`[v2 调整]`

### 模块 7: 页面组装 (`routes/sensors.tsx`)

- 顺序不变：`sensors-header` → `sensor-grid` → `network-health`
- 新增：`trpc.sensor.list.useQuery()` 在页面级发起一次查询，通过 props 向下传递给 `sensor-grid`、`network-health`，避免重复请求 `[v2 新增]`
- 加载态：查询 pending 时展示 `@air/ui/components/skeleton`（已有组件，复用而非新增）
- 浮动按钮在页面级渲染，保证滚动时始终可见（未变更）

## 接口契约 `[v2 新增]`

| Procedure         | 类型       | 输入                                                              | 说明                     |
| ------------------ | ---------- | ------------------------------------------------------------------- | ------------------------ |
| `sensor.list`       | query      | 无                                                                  | 返回全部传感器节点        |
| `sensor.create`     | mutation   | `{ name, roomId, battery, signal, state }`                          | 新增节点，`lastSyncAt` 由服务端写入当前时间 |
| `sensor.update`     | mutation   | `{ id, name?, roomId?, battery?, signal?, state? }`                 | 部分字段更新              |
| `sensor.delete`     | mutation   | `{ id }`                                                            | 删除节点                  |

## 数据模型

`SensorNode` 类型不再手写，改为从 `packages/db/src/schema/sensor.ts` 用 Drizzle `InferSelectModel` 推断，前端通过 `AppRouter["sensor"]["list"]` 的返回类型消费（tRPC 端到端类型推断，见 [[backend-api]]）：

```ts
// packages/db/src/schema/sensor.ts
export const sensorNode = pgTable(
  "sensor_node",
  {
    id: text("id").primaryKey(),
    name: text("name").notNull(),
    roomId: text("room_id").notNull(),
    battery: integer("battery").notNull(),
    signal: text("signal").notNull(),
    state: text("state").notNull(),
    lastSyncAt: timestamp("last_sync_at").notNull(),
    createdAt: timestamp("created_at").defaultNow().notNull(),
    updatedAt: timestamp("updated_at").defaultNow().$onUpdate(() => new Date()).notNull(),
  },
  (table) => [index("sensor_node_room_id_idx").on(table.roomId)],
);

export type SensorNode = typeof sensorNode.$inferSelect;
```

本 feature 新增派生类型（不变）：

```ts
// apps/web/src/lib/aura-monitor/aggregate.ts
type NetworkHealth = {
  coveragePercent: number;
  summary: string;
};
```

## 安全考虑

- `sensor.create`/`sensor.update` 的输入必须用 zod schema 校验（`signal`/`state` 用枚举限定取值范围），不信任前端传入的原始字符串（见 [[security]]）
- `sensor.delete` 前端必须走 `alert-dialog` 二次确认，避免误删
- 数据库连接凭据通过 `@air/env/server` 注入，`packages/db` 不硬编码连接串（沿用既有约定）
- 由于不做鉴权，`sensor` router 的写操作对局域网内任何访问者开放，与现有 `todoRouter` 风险等级一致；如后续需要收紧，应在鉴权体系引入后统一处理，不在本次变更范围内单独加固

## 技术决策

| 决策                     | 选项                                             | 理由                                                                 |
| ------------------------ | ------------------------------------------------- | ---------------------------------------------------------------------- |
| 未落地交互的处理方式      | `sonner` toast 占位反馈（Filter/Sync All/View Coverage Map/Download Report） | PRD 仍排除真实硬件配网/同步，这几项操作维持 v1 设计不变                 |
| 更多操作入口组件          | 复用 `@air/ui/components/dropdown-menu`           | 已有现成组件                                                          |
| 覆盖健康度计算口径         | 在线设备占比                                       | 未变更，算法不受数据源切换影响                                         |
| CRUD 鉴权                | 不鉴权（`publicProcedure`）`[v2]`                  | 与现有 `todoRouter` 一致；PRD Out of Scope 明确排除用户账户体系          |
| `roomId` 关联方式        | 字符串引用 mock 房间，非真实外键 `[v2]`             | Overview/History 的房间数据仍是 mock（PRD Out of Scope），只有 Sensor 本身转为真实持久化，避免为了一个字段引入房间表 |
| id 生成策略              | 应用层 `crypto.randomUUID()` `[v2]`                | 与 `todo` 的自增 id 不同，节点常需在前端乐观更新/表单场景下预先持有 id，UUID 更合适，风格对齐 `packages/auth` 的 `user.id` |
