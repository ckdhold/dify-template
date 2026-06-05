# 前端测试指南

本文档是 Dify 脚手架前端的**完整测试规范**。目标：可读、易改、可复用、易调试。编写/重构/修复测试时默认遵守以下规则。

## 运行测试

在 `web/` 目录执行；在仓库根目录请加前缀 `pnpm -C web`。

```bash
# 全部测试
pnpm test

# 监听模式
pnpm test --watch

# 覆盖率
pnpm test --coverage

# 指定文件
pnpm test path/to/file.spec.tsx
```

## 项目测试配置

- **配置**：`vite.config.ts` 使用 `happy-dom`、Testing Library 预设与路径别名 `@/...`。新增 transformer 或 mapper 前先查看该文件。
- **命名**：与被测文件同级的 `__tests__/ComponentName.spec.tsx`。
- **位置**：`foo/index.tsx` → `foo/__tests__/index.spec.tsx`；`foo/bar.ts` → `foo/__tests__/bar.spec.ts`。
- **全局 setup**：`vitest.setup.ts` 已导入 `@testing-library/jest-dom`、每测后 `cleanup()`，并定义共享 mock（如 `react-i18next`）。环境级 mock（`ResizeObserver`、`matchMedia` 等）放此处。
- **共享 mock**：放在 `web/__mocks__/`，用 `vi.mock('module-name')` 引用。
- **Mock 行为**：模块不会自动 mock；在测试中 `vi.mock(...)` 或在 `vitest.setup.ts` 全局 mock。
- **分析脚本**：`web/scripts/analyze-component.js`
  - `pnpm analyze-component <path>` — 分析并生成测试提示
  - `pnpm analyze-component <path> --json` — JSON 输出
  - `pnpm analyze-component <path> --review` — 测试评审提示
  - `pnpm analyze-component --help` — 帮助
- **集成套件**：`web/__tests__/` 放跨组件流程；端到端风格优先放这里，不要混进组件目录。

## 编写原则

- **一测一行为**：每个用例验证一个用户可观察行为。
- **黑盒优先**：断言外部行为，避免实现细节；优先 `getByRole`、正则 `/text/i`。
- **可访问性选择器优先**：`getByRole`（含 name）→ `getByLabelText` → `getByPlaceholderText` → `getByText` → `within`。无用户可感知语义时才用 `getByTestId`（如 mock 边界、虚拟列表、第三方控件）。
- **先修 markup 再改选择器**：找不到控件时先补语义 HTML、可访问名称或 label，而不是加 `data-testid`。
- **命名**：`should <行为> when <条件>`；用 `describe` 分组场景。
- **AAA / Given-When-Then**：Arrange、Act、Assert 结构清晰。
- **断言最小充分**：只保留表达行为本质的期望。
- **测试数据**：优先 builder/factory，避免大段硬编码。
- **去抖动**：控制时间、随机、网络、并发与顺序。
- **快且稳**：单测毫秒级；集成测隔离跨模块行为。
- **`describe` 注释**：每个块前简短说明场景。

## 组件复杂度

用 `pnpm analyze-component <path>` 分析后选型：

### 极复杂（复杂度 > 50）

- 先拆分组件
- 集成测覆盖复杂流程
- `test.each()` 数据驱动
- 关键路径可加性能基准

### 复杂（30–50）

- 多个 `describe` 分组
- 测功能组合
- 保持结构可维护

### 大文件（500+ 行）

- 考虑拆分
- 按区块测
- 用 helper 降低复杂度

## 基础约定

- ✅ AAA：Arrange → Act → Assert
- ✅ 命名：`"should [行为] when [条件]"`
- ✅ TypeScript：不用 `any`
- ✅ **清理**：`vi.clearAllMocks()` 放在 `beforeEach()`，不要 `afterEach()`，避免 `toHaveBeenCalledWith` 等受污染。

### Test ID 策略

`data-testid` 是最后手段。优先 `getByRole('button', { name: /save/i })` 等；用 `userEvent` 模拟真实交互。仅为测试而存在的生产 `data-testid` 在可用语义选择器时应删除。保留场景：无稳定语义的 mock 子树、Monaco/Canvas/图表、第三方控件。

**Mock 组件必须反映真实条件渲染**；与真实组件不一致会导致假阳性、漏测、状态泄漏。

**规则摘要**：

1. 真实组件在条件下不渲染时，mock 同样不渲染。
2. 共享 overlay 等状态用模块级变量，在 `beforeEach` 重置。
3. 仅在测真实 `setTimeout`/动画等时使用 `vi.useFakeTimers()`。
4. 项目内组件优先真实 import，只 mock 外部依赖与难搭的 Provider。
5. **不要 mock** `@/app/components/base/*` 与 `@langgenius/dify-ui/*` 原语。

## 目录级测试策略

测试**整个目录**时：

- 覆盖目录内**所有**文件，不只 `index`。
- 目标：目录内容尽可能完整覆盖。
- **单 spec 集成**（相关组件）：少 mock，用真实组件；只 mock API、复杂 Provider、第三方库。
- **多 spec 单元**（复杂目录）：每组件/ hook 一个文件。

集成测：**不要** mock base 与 dify-ui；**不要** mock 同目录兄弟组件。

## 专用依赖的组件

组件独有 hook/工具时：与组件写集成测；依赖的边界 case 再写单测；避免在集成测里 mock 专用依赖；涉及时序用 fake timers；测用户行为而非实现细节。

## 测试场景

### 1. 渲染（必选）

关键元素存在；用语义查询。

### 2. Props（必选）

覆盖改变可观察行为的 props 组合、默认值与无效组合的用户可见反馈。

### 3. 状态管理

初始 UI、交互后的 UI/副作用；异步用 `waitFor`/`findBy*`。

#### Context / Provider / Store

- 用真实 Provider 包裹（`web/context` 等）。
- 测试间重置 store、Query cache。
- Hook 用 `renderHook` + wrapper。
- Mock 数据用工厂函数 + 真实类型（见 `__mocks__/provider-context.ts`）。

### 4. 性能

仅在 memo/订阅影响可观察行为时测。

### 5. 事件

点击、change、submit、键盘；覆盖 preventDefault / 冒泡相关场景。

### 6. API 与异步

- Mock `@/service/*` 或 `fetch`/`ky`
- 测重试、错误提示
- `waitFor` 处理异步
- 每 spec 新建 `QueryClient` + Provider
- fake timers 时清理定时器与 pending promise

### 7. Next.js 路由

Mock `useRouter`、`usePathname`、`useSearchParams` 等实际用到的 hook。

#### 7.1 `nuqs`

- 运行时：`NuqsAdapter` 已在 `app/layout.tsx`。
- 测试：用 `NuqsTestingAdapter`（`@/test/nuqs-testing`）。
- 通过 `onUrlUpdate` 断言 URL，不只断言 router mock。
- 自定义 parser 保持 parse/serialize 可逆；覆盖 `%2F`、`%25`、空格等。
- 断言 `clearOnDefault` 清除参数行为。

```tsx
import { renderHookWithNuqs } from '@/test/nuqs-testing'

it('should update query with push history', async () => {
  const { result, onUrlUpdate } = renderHookWithNuqs(() => useMyQueryState(), {
    searchParams: '?page=1',
  })

  act(() => {
    result.current.setQuery({ page: 2 })
  })

  await waitFor(() => expect(onUrlUpdate).toHaveBeenCalled())
  const update = onUrlUpdate.mock.calls.at(-1)![0]
  expect(update.options.history).toBe('push')
  expect(update.searchParams.get('page')).toBe('2')
})
```

### 8. 边界（必选）

null/undefined/空值、边界、错误态、加载态、异常输入。

### 9. 测试数据 Builder

复杂实体用带默认值、可链式覆盖的 Builder。

### 10. 可访问性（可选）

键盘、ARIA、焦点、读屏。Dify 以桌面为主；除非组件有响应式/移动端特有行为，否则普通单测不必加移动端断言。

### 11. 快照（慎用）

仅用于静态、确定性片段；行为仍优先显式断言。

## 代码风格示例

```tsx
import { fireEvent, render, screen, waitFor } from '@testing-library/react'
import Component from './index'

vi.mock('@/service/api')
vi.mock('next/navigation', () => ({
  useRouter: () => ({ push: vi.fn() }),
  usePathname: () => '/test',
}))

let mockSharedState = false

describe('ComponentName', () => {
  beforeEach(() => {
    vi.clearAllMocks()
    mockSharedState = false
  })

  describe('Rendering', () => {
    it('should render without crashing', () => {
      render(<Component title="Test" />)
      expect(screen.getByText('Test')).toBeInTheDocument()
    })
  })
})
```

## Dify 特有组件

### 通用

1. **i18n**：全局 mock 在 `vitest.setup.ts`。自定义翻译用 `@/test/i18n-mock` 的 `createReactI18nextMock`。
2. **表单**：充分测校验逻辑。
3. **条件渲染 mock**：共享 `open` 状态时在 `beforeEach` 重置（见原文 Overlay mock 示例）。

### 工作流（`workflow/`）

节点配置、校验、变量传递、边连接、错误处理、完整执行路径。

### 数据集（`dataset/`）

上传、文件类型、分页、搜索过滤、格式、错误态。

### 配置（`app/configuration`、`config/`）

表单校验、保存/重置、必填/可选、持久化、错误提示、默认值。

## 策略速查

**必选**：能渲染、Props、边界。

**按存在性**：state、effect、事件、API、路由、memo、工作流、数据集、配置。

**复杂度 30+**：多 `describe`、集成场景、必要时先拆分组件。

## 覆盖率目标

为**单个文件**生成测试时，目标尽量一次到位：

- 100% 函数覆盖
- 100% 语句覆盖
- >95% 分支与行覆盖

## 调试

```typescript
screen.debug()
screen.debug(screen.getByRole('button'))
```

**查询优先级**：`getByRole` → `getByLabelText` → `getByPlaceholderText` → `getByText` → `getByDisplayValue` → `getByAltText` → `getByTitle` → `getByTestId`。

```typescript
await waitFor(() => {
  expect(screen.getByText('Loaded')).toBeInTheDocument()
})
const element = await screen.findByText('Async Content')
```

## 参考

- [index.spec.tsx](../app/components/base/action-button/__tests__/index.spec.tsx)
- [Vitest](https://vitest.dev/guide)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro)
- [Testing Library 最佳实践](https://kentcdodds.com/blog/common-mistakes-with-react-testing-library)

---

**记住**：测试不仅为了覆盖率，更是为了保证质量与可维护性。好的测试应清晰、简洁、有意义。
