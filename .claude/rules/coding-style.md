---
description: 代码风格规范（Biome/Ultracite 强制执行）
---

# 代码风格

本项目由 Biome (`biome.json`, 继承 `ultracite/biome/core`、`ultracite/biome/react`、`ultracite/biome/tanstack`) 强制格式化与 lint。**大多数问题会被自动修复** —— `.claude/settings.json` 中配置了 `PostToolUse` hook，每次 `Write`/`Edit` 后自动执行 `pnpm run fix`。写代码时仍应遵循以下约定，减少无谓的 diff：

## 格式化

- 缩进使用 **tab**（`formatter.indentStyle: "tab"`）
- 字符串统一使用**双引号**
- import 自动排序整理（`assist.source.organizeImports: "on"`），无需手动排序
- Tailwind class 通过 `useSortedClasses` 规则自动排序（适用于 `clsx`、`cva`、`cn` 调用）

## Biome 强制的 style 规则

- 禁止修改函数参数 (`noParameterAssign`)
- 字面量常量使用 `as const` (`useAsConstAssertion`)
- 默认参数放在最后 (`useDefaultParameterLast`)
- enum 成员必须显式初始化 (`useEnumInitializers`)
- JSX 自闭合元素必须自闭合 (`useSelfClosingElements`)
- 一个 `const`/`let` 语句只声明一个变量 (`useSingleVarDeclarator`)
- 不使用无占位符的模板字符串 (`noUnusedTemplateLiteral`)
- 使用 `Number.xxx` 命名空间而非全局函数 (`useNumberNamespace`)
- 不写可被推断的类型注解 (`noInferrableTypes`)
- 不写多余的 `else`（配合 early return）(`noUselessElse`)

## 类型安全

- 优先使用 `unknown` 而非 `any`
- 用 TypeScript 类型收窄代替类型断言
- 用有意义的具名常量替代魔法数字

## 现代 JS/TS

- 回调和短函数使用箭头函数
- 优先 `for...of` 而非 `.forEach()` 或下标 `for`
- 使用 `?.` 和 `??` 做安全的属性访问
- 优先模板字符串而非字符串拼接
- 优先解构赋值
- 默认 `const`，需要重新赋值才用 `let`，禁止 `var`

## 异步

- async 函数中的 Promise 必须 `await`
- 优先 `async/await`，避免链式 `.then()`
- 用 `try-catch` 有意义地处理错误，不要空转 rethrow
- 不要用 async 函数作为 Promise executor

## React/JSX（详见 [[frontend]]）

- 函数组件，不用 class 组件
- Hooks 只能在顶层调用，不可条件调用
- `useEffect` 等依赖数组必须完整且正确
- 列表 `key` 优先用稳定 ID，不用数组下标
- 不在组件内部定义组件
- React 19：使用 `ref` 作为 prop，而非 `React.forwardRef`

## 错误处理

- 生产代码中移除 `console.log`、`debugger`、`alert`
- 抛出 `Error` 对象并附带描述性 message，不抛字符串
- 用 early return 减少嵌套

## 性能

- 避免在循环的累加器中使用扩展运算符
- 正则字面量提到顶层，不要在循环内创建
- 优先具名导入而非命名空间导入
- 避免 barrel 文件（全量 re-export 的 index 文件）
