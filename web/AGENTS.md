## 前端工作流

- 详细说明见 `./docs/test.md` 与 `./docs/lint.md`（中文）。

## 浮层组件（强制）

- `../packages/dify-ui/README.md` 定义 overlay 原语、Portal、根节点 `isolation: isolate` 及 `z-50` / `z-60` 层级约定。
- `./docs/overlay.md` 记录当前 web 浮层最佳实践（中文）。
- 新增或修改代码时，**仅**使用 `@langgenius/dify-ui/*` 的浮层原语。
- 不要从 `@/app/components/base/*` 引入浮层；改动旧代码时应迁移到 dify-ui。

## 设计 Token 映射

- 将 Figma 设计转为代码时，阅读 `../packages/dify-ui/AGENTS.md` 中 Figma `--radius/*` 与 Tailwind `rounded-*` 的映射（两档相差一步）。

## 客户端状态管理

- 单组件状态：组件内 `useState`。
- 功能内共享的简单状态：功能级 Jotai atom（共享数据源、派生值、共享动作）。
- 工作流画布、拖拽、缩放、面板等高频交互：使用现有 feature store。
- 用户偏好、已关闭提示、UI 默认值等低频持久化：使用 `@/hooks/use-local-storage`；不要用 localStorage 作为应用状态的实时数据源。
- 高频交互：交互过程中更新 feature 状态，仅在提交或稳定后写入 storage。
- 不要在业务代码中直接访问 `localStorage` / `window.localStorage` / `globalThis.localStorage`。
- 不要用临时全局事件监听共享状态；优先 atom、现有 store 或集中订阅 hook。

## 自动化测试生成

- 以 `./docs/test.md` 为权威规范；编写或修改测试前重新阅读并全部遵守。
- 所有前端测试还必须符合 `frontend-testing` skill，视为硬性约束。
