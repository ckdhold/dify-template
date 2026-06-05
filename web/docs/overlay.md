# 浮层（Overlay）最佳实践

在新增或修改的 web 代码中，使用 `@langgenius/dify-ui/*` 浮层原语。不要从 `@/app/components/base/modal`、`dialog`、`drawer` 等遗留路径引入。

## 原语选择

- **`@langgenius/dify-ui/dialog`**：需要焦点管理、滚动锁定、Esc、点击外部关闭的模态层。
- **`@langgenius/dify-ui/alert-dialog`**：仅用于破坏性操作或必须确认的场景。
- **`@langgenius/dify-ui/drawer`**：侧边栏、设置面板、嵌套编辑面板；不要另写 web drawer 包装。
- **`@langgenius/dify-ui/popover`** 或 web 的 `Infotip`：说明文字、长帮助、富布局或可交互内容。
- **`@langgenius/dify-ui/tooltip`**：仅用于短、非交互标签，且触发器已有可访问名称。

## 使用偏好

- 优先语义最明确的原语，而不是给通用 `Dialog` 堆样式。
- 业务状态、埋点或清理逻辑依赖开关时，使用受控 `open` / `onOpenChange`。
- 使用原语自带的 Portal / Content，不要手写 Portal 包裹。
- 按钮类触发器用真实 `<button type="button">`；非按钮触发器才用 `nativeButton={false}`。
- 可见 `?` 帮助用 `Infotip`；纯图标触发器需提供可访问名称。
- 背景、z-index、Portal 等放在共享原语或业务包装内，不要在调用处重复。

## 层级

挂到 `body` 的 Dify UI 浮层使用 `z-50`，Toast 使用 `z-60`。应用根节点须保持 `isolation: isolate` 的堆叠上下文。

不要在调用处写 `z-9999` 等覆盖。若浮层被裁剪或遮挡，应修正父级浮层结构，而不是抬高子原语 z-index。
