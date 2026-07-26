# air

TypeScript monorepo built on Better-T-Stack: React (TanStack Router) frontend, Hono + tRPC backend, Drizzle ORM on PostgreSQL, Better-Auth for authentication.

## 技术栈

- 语言: TypeScript (strict, `strictNullChecks`)
- 前端: React 19, TanStack Router, TanStack Query, TanStack Form, TailwindCSS v4, shadcn/ui (via `@air/ui`)
- 后端: Hono, tRPC v11, Better-Auth
- 数据库: PostgreSQL + Drizzle ORM (`drizzle-kit`)
- 文档站: Fumadocs (React Router)
- 构建/monorepo: Turborepo + pnpm workspaces (`packages:` in `pnpm-workspace.yaml`, catalog for shared deps)
- Lint/格式化: Biome via Ultracite preset (`biome.json` extends `ultracite/biome/*`)
- Git hooks: Husky (`pre-commit` runs `ultracite fix` and re-stages)

## 常用命令

- 安装依赖: `pnpm install`
- 开发运行 (全部): `pnpm dev`
- 开发运行 (仅 web): `pnpm dev:web`
- 开发运行 (仅 server): `pnpm dev:server`
- 构建: `pnpm build`
- 类型检查: `pnpm check-types`
- Lint 检查: `pnpm check` (`ultracite check`)
- Lint 自动修复: `pnpm fix` (`ultracite fix`)
- 数据库同步 schema: `pnpm db:push`
- 数据库生成 migration: `pnpm db:generate`
- 数据库执行 migration: `pnpm db:migrate`
- 数据库 studio: `pnpm db:studio`

开发时: web 运行在 `http://localhost:3001`，server (API) 运行在 `http://localhost:3000`，fumadocs 运行在 `http://localhost:4000`。

## 目录结构

```
apps/
  web/           # TanStack Router 前端 (文件式路由 src/routes/**)
  server/        # Hono 入口，挂载 tRPC 与 Better-Auth handler
  fumadocs/      # 文档站 (React Router + fumadocs-mdx)
packages/
  api/           # tRPC router 定义 (src/routers/**), context
  auth/          # Better-Auth 配置 (drizzle adapter)
  db/            # Drizzle schema (src/schema/**) 与 db client
  env/           # 环境变量校验 (@t3-oss/env-core + zod), server/web 两套
  ui/            # 共享 shadcn/ui 组件 (@air/ui)
  config/        # 共享 tsconfig 等基础配置
docs/            # 产品需求文档 (PRD)
```

包之间通过 `workspace:*` 相互依赖；跨包共享的第三方依赖版本统一定义在 `pnpm-workspace.yaml` 的 `catalog`。

## 规则

@rules/coding-style.md
@rules/testing.md
@rules/security.md
@rules/git-workflow.md
@rules/frontend.md
@rules/backend-api.md
@rules/database.md
