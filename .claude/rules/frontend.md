---
description: 前端规范（web app + 共享 UI 包）
globs: apps/web/**, apps/fumadocs/**, packages/ui/**
---

# 前端

`apps/web` 是主前端应用（TanStack Router + TanStack Query + TailwindCSS v4），`packages/ui` 是跨应用共享的 shadcn/ui 组件库，`apps/fumadocs` 是独立的文档站（React Router）。

## 路由 (`apps/web`)

- 使用 TanStack Router **文件式路由**，路由文件位于 `src/routes/**`；`routeTree.gen.ts` 是生成文件，禁止手动编辑（已在 `.gitignore`/Biome ignore 中排除）
- 需要登录态的页面放在 `src/routes/_auth/` 分组下（参考 `src/routes/_auth/dashboard.tsx`、`src/routes/_auth/route.tsx` 做鉴权守卫）
- 路由内跳转使用 `useNavigate`/`Link`，不要用原生 `window.location`

## 数据请求

- 通过 `@air/api` 暴露的 `AppRouter` 类型，用 `@trpc/tanstack-react-query` 调用后端（见 `src/utils/trpc.ts`），保持端到端类型安全，不要手写 fetch 调用后端 API
- 查询/变更使用 TanStack Query 的 hooks，加载状态复用 `src/components/loader.tsx`

## 表单

- 表单使用 `@tanstack/react-form`（见 `sign-in-form.tsx`、`sign-up-form.tsx`），配合 `zod` schema 通过 `validators.onSubmit` 做校验，不要在 handler 内手写校验逻辑
- 提交反馈使用 `sonner` 的 `toast.success`/`toast.error`，错误信息优先取用后端返回的 `error.error.message`

## 认证

- 客户端认证通过 `src/lib/auth-client.ts`（Better-Auth client），使用 `authClient.useSession()`、`authClient.signIn.email()` 等，不要绕过它直接调用 `/api/auth/*`

## UI 组件 (`packages/ui`)

- 通用/跨应用复用的组件放进 `packages/ui/src/components`，通过 `@air/ui/components/*` 导入（见 `sign-in-form.tsx` 中 `@air/ui/components/button`）
- 只有单个 app 专用、不跨应用复用的组件才放在 `apps/web/src/components`
- 全局样式与设计 token 改在 `packages/ui/src/styles/globals.css`，不要在各 app 内重复定义
- 深色模式通过 `next-themes`（`theme-provider.tsx`、`mode-toggle.tsx`）实现，新增主题相关样式需同时适配 light/dark

## 组件与 Hooks 约定（同时见 [[coding-style]]）

- className 使用 `cn`/`clsx`/`cva` 组织，Biome 会自动排序（`useSortedClasses`）
- 优先使用 shadcn/`@base-ui/react` 提供的原语组合，而不是从零实现交互组件
- 图片使用合适的组件形式，避免裸 `<img>` 缺少尺寸/alt
