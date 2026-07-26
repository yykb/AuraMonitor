# AuraMonitor PRD

## 变更记录

| 日期       | 版本 | 说明                                                                 |
| ---------- | ---- | -------------------------------------------------------------------- |
| 2026-07-22 | v1   | 初始 PRD                                                              |
| 2026-07-22 | v2   | Sensor Management 新增真实后端持久化 CRUD（新增/编辑/删除传感器节点），相应调整 Scope、Data Requirements、Acceptance Criteria |

## 1. Product Overview

AuraMonitor 是一款面向家庭场景的智能空气环境监测系统，用于实时展示全屋空气质量、管理环境传感器节点，并分析历史空气质量趋势。产品定位为 “The Quiet Guardian”，强调低干扰、可信赖、清晰易读的家庭环境健康监控体验。

## 2. Goals

- 帮助用户快速判断当前全屋空气是否安全。
- 让用户定位异常房间、异常指标和告警原因。
- 提供传感器在线状态、信号、电量和网络覆盖健康度。
- 通过历史趋势帮助用户理解 PM2.5、CO2、温湿度等指标变化规律。
- 以轻量、玻璃拟态、绿色/蓝色状态色为核心视觉语言，保持安静、专业、可信的体验。

## 3. Target Users

- 关注家庭空气质量、儿童房/卧室环境健康的家庭用户。
- 使用多个空气传感器、新风、净化器或排风设备的智能家居用户。
- 希望通过历史数据优化通风、净化和睡眠环境的人群。

## 4. Scope

### In Scope

- 实时空气质量概览页面。
- 传感器管理中心页面。
- 历史趋势分析页面。
- 左侧导航与页面切换。
- 关键指标、告警、趋势图的静态前端实现。
- 传感器节点的真实后端持久化 CRUD（新增、编辑、删除、查询），数据落库 PostgreSQL。`[v2 新增]`

### Out of Scope

- 真实硬件配网流程（新增节点为记录层面的 CRUD，不涉及真实设备配对/通信）。
- 用户账户体系（传感器 CRUD 接口暂不做鉴权，与现有 `todoRouter` 一致按公开数据处理）。
- Overview、History 页面的真实后端 API 接入，仍使用静态 mock 数据。`[v2 调整: 原“真实后端 API 接入”改为仅排除 Overview/History，Sensor 数据已转为真实后端]`
- 告警推送、短信、邮件或移动端通知。
- 设备固件升级。

## 5. Information Architecture

应用包含 3 个主页面：

1. Overview
   - 当前空气质量主展示
   - 总体概述
   - 告警信息
   - PM2.5、CO2、温度、湿度指标卡
   - 各房间温湿度展示

2. History
   - PM2.5 历史趋势
   - 房间对比趋势
   - Smart Insights
   - CO2 历史趋势
   - 统计摘要卡

3. Sensors
   - 传感器节点卡片
   - 传感器在线/离线状态
   - 电量与信号
   - 添加节点入口
   - Network Health 覆盖健康度

## 6. Functional Requirements

### 6.1 Navigation

- 用户可以通过左侧导航在 Overview、History、Sensors 三个页面之间切换。
- 当前页面导航项必须展示选中状态。
- 移动端需要提供顶部三项切换导航。
- Sensors 页面应作为独立页面展示，不应嵌入 Overview 滚动内容中。

### 6.2 Overview

- 页面顶部左侧展示全屋 AQI 主指标。
- AQI 主展示需要包含：
  - AQI 数值
  - 空气质量状态
  - 环形进度/仪表视觉
- 主展示右侧展示总体空气质量概述。
- 页面顶部右侧展示告警信息列表。
- 告警信息应区分至少三种状态：
  - 注意/预警
  - 普通提醒
  - 正常状态
- 页面中部展示关键环境指标：
  - PM2.5
  - CO2
  - 温度
  - 湿度
- 页面下方展示各房间温湿度。
- 每个房间卡片应包含：
  - 房间名称
  - 状态标签
  - 温度
  - 湿度

### 6.3 Sensor Management

- 页面标题为 Sensor Management。
- 顶部需要提供 Filter 和 Sync All 操作。
- 传感器以卡片网格展示。
- 每个传感器卡片应包含：
  - 设备名称
  - 在线/离线状态
  - 电量
  - 信号质量
  - 最后同步时间
  - 更多操作入口
- 离线设备需要有明显的异常状态视觉。
- 页面需要提供 Add New Node 虚线卡片，用于扩展传感器网络。
- Add New Node 卡片与右下角浮动添加按钮点击后应打开新增传感器表单（名称、所属房间、初始电量、初始信号、初始在线状态），提交后写入数据库并刷新列表。`[v2 新增]`
- 传感器卡片的"更多操作"入口应提供编辑与删除：编辑复用新增表单并预填当前数据；删除需二次确认，确认后从数据库移除该记录。`[v2 新增]`
- 传感器的新增/编辑/删除结果需要持久化，刷新页面后数据保持不变。`[v2 新增]`
- Filter、Sync All 仍为静态占位交互，不在本次 CRUD 范围内（不涉及真实设备通信）。`[v2 说明]`
- 页面底部展示 Network Health 模块。
- Network Health 模块应包含：
  - 当前覆盖健康度百分比
  - 覆盖说明
  - View Coverage Map 操作
  - Download Report 操作
  - 右下角浮动添加按钮

### 6.4 History & Trends

- 页面标题为 History & Trends。
- 顶部提供时间范围切换：
  - 24H
  - 7D
  - 30D
- 顶部提供 Comparison Mode 操作。
- 主图展示 PM2.5 趋势。
- PM2.5 趋势图应支持至少两个空间维度对比：
  - Living Room
  - Bedroom
- 右侧展示 Smart Insights。
- Smart Insights 至少包含：
  - 通风趋势洞察
  - CO2 峰值洞察
  - 湿度舒适度洞察
- 下方展示 CO2 Levels 长图。
- 页面底部展示统计摘要：
  - Max PM2.5
  - Avg Humidity
  - Temp Stability
  - Ventilation Score

## 7. Data Requirements

`RoomMetric`、`TrendPoint` 当前版本使用静态 mock 数据（Overview、History 页面）。`SensorNode` 自 v2 起为真实后端持久化数据（PostgreSQL，通过 Drizzle ORM），新增 `createdAt`/`updatedAt` 时间戳字段，其余字段与下方结构一致。`[v2 调整]`

后续接入真实数据时建议的数据结构：

```ts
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

type SensorNode = {
  id: string;
  name: string;
  roomId: string;
  battery: number;
  signal: "max" | "excellent" | "good" | "weak" | "lost";
  state: "online" | "offline";
  lastSyncAt: string;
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

## 8. UX Requirements

- 信息层级必须优先回答 “当前空气是否安全”。
- 告警信息必须位于 Overview 首屏右侧或明显位置。
- 数据卡片应使用等宽数字样式，避免数值变化造成跳动。
- 状态色使用规则：
  - 绿色：健康、在线、安全
  - 蓝色：技术指标、对比数据、普通信息
  - 黄色：注意、轻度异常
  - 红色：离线、严重异常
- 页面不应依赖长滚动展示多个主页面。
- 左侧导航必须始终清晰展示当前位置。

## 9. Acceptance Criteria

- 用户点击 Overview、History、Sensors 后，页面内容切换且选中态正确变化。
- Overview 不再展示为单纯指标卡堆叠，应包含 AQI 主展示、总体概述、告警、关键指标、房间温湿度。
- Sensors 页面不使用表格作为主要布局，应使用设备卡片网格。
- Sensors 页面必须包含 Add New Node 和 Network Health 模块。
- 新增、编辑、删除传感器节点后数据需持久化，刷新页面仍保留最新状态；删除操作必须经过二次确认。`[v2 新增]`
- History 页面必须包含 PM2.5 双线趋势、Smart Insights、CO2 图和底部统计卡。
- 页面在桌面宽度下与 Stitch 设计的信息结构一致。
- 移动端导航可用，内容不应发生明显重叠。

## 10. Future Enhancements

- 接入真实传感器 API。
- 增加告警规则配置。
- 增加房间详情页。
- 增加设备添加/配网流程。
- 增加趋势图 hover tooltip 和时间范围筛选。
- 增加深色模式。
- 增加新风、净化器、排风设备联动控制。
