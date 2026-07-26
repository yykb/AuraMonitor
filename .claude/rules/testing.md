---
description: 测试约定
---

# 测试

**当前项目尚未接入任何测试框架**（未发现 vitest/jest/playwright 依赖，也没有 `*.test.*`/`*.spec.*` 文件，各 package.json 中也没有 `test` 脚本）。在明确要求前不要假设存在测试基础设施。

## 添加测试时的约定（遵循 Ultracite/Biome 规则）

- 断言必须写在 `it()`/`test()` 块内，不要写在外部
- 异步测试使用 `async/await`，不使用 `done` 回调
- 提交的代码中不允许出现 `.only` 或 `.skip`
- 测试文件结构保持扁平，避免过深的 `describe` 嵌套
- monorepo 下新增测试应作为对应 package/app 的本地脚本（如 `packages/db` 的 `check-types` 模式），并在 `turbo.json` 中补充对应 task（如 `test`），以便被 turbo 缓存和依赖图追踪

## 引入新测试框架前

- 优先选择与现有技术栈契合的方案（例如 Vite 生态下的 Vitest，用于 `apps/web`；Node/Hono 场景可用 Vitest 或内置 test runner）
- 在 `turbo.json` 中新增 `test` task 并设置合理的 `dependsOn`/`inputs`/`outputs`，与现有 `build`/`check-types` task 保持一致风格
