---
description: 后端 API 规范（Hono + tRPC）
globs: apps/server/**, packages/api/**, packages/auth/**
---

# 后端 API

`apps/server` 是 Hono 入口，实际业务逻辑（tRPC router）在 `packages/api`，认证逻辑在 `packages/auth`。

## Hono 入口 (`apps/server/src/index.ts`)

- 中间件顺序：`logger()` → `cors()` → Better-Auth handler (`/api/auth/*`) → tRPC handler (`/trpc/*`)，新增全局中间件时保持该顺序合理性
- CORS 配置来自 `env.CORS_ORIGIN`（详见 [[security]]），不要硬编码 origin
- server 端口固定为 `3000`（`serve({ fetch: app.fetch, port: 3000 })`），如需更改需同步更新 README 与 `@air/env` 中 `CORS_ORIGIN`/客户端 baseURL

## tRPC router (`packages/api`)

- 所有业务路由挂在 `packages/api/src/routers/*.ts`，并在 `routers/index.ts` 的 `appRouter` 中注册（参考 `todoRouter` 的接入方式）
- 区分 `publicProcedure`（无需登录）与 `protectedProcedure`（需要 session，定义在 `packages/api/src/index.ts`），涉及用户数据的接口一律用 `protectedProcedure`，通过 `ctx.session.user` 取用户信息
- 每个 procedure 的输入必须用 `zod` 的 `.input(z.object({...}))` 显式校验，不要信任未经校验的 `input`
- `context.ts` 中的 `createContext` 是 session 注入的唯一入口，不要在 procedure 内部重复调用 `auth.api.getSession`

## 数据访问

- router 内直接通过 `@air/db` 导出的 `db` 实例查询（`db.select().from(todo)` 等），保持与 `packages/db/src/schema/**` 定义的表结构一致
- 涉及多表操作或需要事务保证时，使用 drizzle 的事务 API，不要在 router 里手写裸 SQL 拼接

## 错误处理

- procedure 内部错误使用 tRPC 的 `TRPCError`（参考 `protectedProcedure` 中 `UNAUTHORIZED` 的用法），附带明确的 `code` 和 `message`，不要静默吞掉异常
