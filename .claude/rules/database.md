---
description: 数据库规范（Drizzle ORM + PostgreSQL）
globs: packages/db/**
---

# 数据库

`packages/db` 是唯一的数据库访问层，基于 Drizzle ORM + PostgreSQL（`pg` 驱动）。

## Schema 组织

- 每张表一个文件，放在 `src/schema/*.ts`，并在 `src/schema/index.ts` 统一导出（参考 `schema/todo.ts`、`schema/auth.ts`）
- 表名与列名使用 **snake_case** 字符串字面量（如 `pgTable("session", { userId: text("user_id") ... })`），TS 侧字段名保持 **camelCase**，两者需显式映射，不要依赖隐式转换
- 主键：简单自增表用 `serial("id").primaryKey()`（如 `todo`），需要外部生成 ID（如 Better-Auth 关联表）用 `text("id").primaryKey()`
- 外键统一加 `onDelete: "cascade"`（除非业务上明确不需要级联删除），并为外键列建索引（参考 `index("session_userId_idx").on(table.userId)`）
- 表间关系通过 `relations()` 显式声明（参考 `userRelations`/`sessionRelations`/`accountRelations`），新增关联表时同步补充

## Migration 流程

- 修改 `src/schema/**` 后必须运行 `pnpm db:generate` 生成 migration，再用 `pnpm db:migrate` 应用；开发环境下也可用 `pnpm db:push` 直接同步（不生成 migration 文件，仅限本地快速迭代）
- 不要手写 migration SQL 去绕过 `drizzle-kit generate`，除非是修复 drizzle 生成结果的已知问题
- `pnpm db:studio` 可视化查看数据，调试时优先用它而不是直接连库改数据

## 时间戳约定

- `createdAt` 用 `timestamp("created_at").defaultNow().notNull()`
- `updatedAt` 用 `.defaultNow().$onUpdate(() => new Date()).notNull()`，保持新表与现有表一致的自动更新行为

## 访问约定（同时见 [[backend-api]]）

- 数据库查询只在 `packages/api` 的 router 或 `packages/auth` 内进行，不要在 `apps/web` 前端代码中直接 import `@air/db`
- 连接与凭据通过 `@air/env/server` 注入，不要在 `packages/db` 内硬编码连接字符串（详见 [[security]]）
