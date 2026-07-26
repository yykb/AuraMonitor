---
description: 安全规范：密钥处理、认证、CORS
---

# 安全

## 密钥与环境变量

- 所有环境变量必须通过 `packages/env` 定义与校验（`@air/env/server`、`@air/env/web`，基于 `@t3-oss/env-core` + zod schema），禁止在代码中直接读取未经校验的 `process.env`
- `.env`、`.env*.local` 已在 `.gitignore` 中排除，禁止提交任何真实密钥（如 `BETTER_AUTH_SECRET`、数据库连接串）到仓库
- 新增环境变量时，同步更新 `packages/env` 中对应的 schema（server 端敏感变量不要暴露到 web 端 schema）

## 认证 (Better-Auth)

- 认证逻辑集中在 `packages/auth`（`drizzleAdapter` + Postgres），不要在 `apps/server` 或 `apps/web` 中绕过 `@air/auth` 直接操作 session/token
- Cookie 属性已配置为 `sameSite: "none"`、`secure: true`、`httpOnly: true`（见 `packages/auth/src/index.ts`），修改时需保持同等或更严格的安全级别
- tRPC 中区分 `publicProcedure` 与 `protectedProcedure`（见 `packages/api/src/index.ts`）；任何需要登录态的接口必须使用 `protectedProcedure`，不要在 handler 内手写 session 判断

## CORS

- `apps/server` 的 CORS 白名单来自 `env.CORS_ORIGIN`（见 `apps/server/src/index.ts`），不要放宽为通配符 `*` 或硬编码额外 origin

## 前端安全（详见 [[frontend]]、[[coding-style]]）

- 避免 `dangerouslySetInnerHTML`，确需使用时必须做输入消毒
- 禁止 `eval()` 或直接赋值 `document.cookie`
- 外链 `target="_blank"` 必须加 `rel="noopener"`
- 所有用户输入（表单、URL 参数）在进入 tRPC procedure 前使用 zod schema 校验（参考 `packages/api/src/routers/todo.ts` 的 `.input(z.object(...))` 模式）

## 依赖与构建产物

- `dist`、`build`、`.turbo` 等产物目录已忽略，不应手动提交
- 新增第三方依赖优先复用 `pnpm-workspace.yaml` 中已有的 `catalog` 版本，避免同一依赖在不同 package 出现版本漂移
