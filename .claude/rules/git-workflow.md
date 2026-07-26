---
description: Git 工作流与提交规范
---

# Git 工作流

当前目录尚未初始化为 git 仓库（无 `.git`），因此无法从历史提交推断风格；以下为基于项目配置（Husky + Ultracite）推断的默认规范，仓库初始化后应据实际团队习惯调整。

## Pre-commit Hook

`.husky/pre-commit` 已配置：提交前自动对暂存文件运行 `ultracite fix` 并重新 `git add`。

- 不要绕过该 hook（禁止 `--no-verify`），如遇 lint 无法自动修复的问题，先手动修复再提交
- 提交前建议本地先跑一次 `pnpm check`，减少 pre-commit 阶段被拦截的概率

## Commit 规范

- 使用 [Conventional Commits](https://www.conventionalcommits.org/) 风格：`feat:`、`fix:`、`chore:`、`refactor:`、`docs:`、`test:` 等前缀
- 涉及特定 workspace 的改动，建议在描述中标明范围，如 `feat(web): ...`、`fix(db): ...`、`feat(api): ...`
- 提交信息聚焦"为什么"而非"做了什么"，diff 本身已能体现改动内容

## 分支命名

- 建议采用 `<type>/<short-description>` 格式，例如 `feat/todo-filters`、`fix/auth-cookie-domain`

## PR / 变更范围

- 这是 pnpm workspace + Turborepo monorepo，跨包改动（如同时改 `packages/db` 的 schema 和 `packages/api` 的 router）应在同一次提交/PR 中保持一致，避免类型不匹配
- 涉及数据库 schema 变更时，务必同时生成/提交对应的 migration（`pnpm db:generate`），不要只改 `packages/db/src/schema/**` 而遗漏 migration 文件
