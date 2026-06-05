# Dify 脚手架 · 前端

基于 [Next.js](https://nextjs.org) 的控制台前端，也可使用 [vinext](https://github.com/cloudflare/vinext) 进行开发。

## 环境要求

- [Node.js](https://nodejs.org)（版本见仓库根 `.nvmrc`）
- [pnpm](https://pnpm.io)

可使用 [Vite+](https://viteplus.dev) 的 `vp` 命令替代 `pnpm`（如 `vp install`、`vp test`）。

> 建议启用 [Corepack](https://github.com/nodejs/corepack) 自动管理包管理器版本：
>
> ```bash
> npm install -g corepack
> corepack enable
> ```

## 源码启动

在**仓库根目录**执行：

1. 安装依赖

   ```bash
   pnpm install
   ```

   > JS 依赖由根目录 `package.json`、`pnpm-lock.yaml`、`pnpm-workspace.yaml`、`.nvmrc` 管理。在根目录安装，在 `web/` 下运行脚本。

2. 配置环境变量

   ```bash
   cp web/.env.example web/.env.local
   ```

   按本地后端地址修改 `NEXT_PUBLIC_API_PREFIX` 等变量。

   > 前后端不同子域时，设置 `NEXT_PUBLIC_COOKIE_DOMAIN=1`，且须在同一顶级域下以共享 Cookie。

3. 启动开发服务

   ```bash
   pnpm -C web run dev
   # 或使用 vinext
   pnpm -C web run dev:vinext
   # 可选：开发代理，对接线上 API
   # 编辑 web/dev-proxy.config.ts、web/.env.local 中的 DEV_PROXY_* 
   pnpm -C web run dev:proxy
   ```

   打开 <http://localhost:3000>。

   编辑 `web/app` 下文件即可热更新。

## 生产部署

构建：

```bash
pnpm -C web run build
```

启动：

```bash
pnpm -C web run start
```

自定义 Docker 镜像（构建上下文为仓库根目录）：

```bash
docker build -f web/Dockerfile -t dify-web .
```

自定义主机与端口：

```bash
pnpm -C web run start --port=3001 --host=0.0.0.0
```

## Storybook

```bash
pnpm -C web storybook
```

访问 <http://localhost:6006>。

## 代码检查

VS Code 用户可将 `.vscode/settings.example.json` 复制为 `.vscode/settings.json`。

详见 [docs/lint.md](./docs/lint.md)（中文）。

## 测试

使用 [Vitest](https://vitest.dev) 与 [React Testing Library](https://testing-library.com/docs/react-testing-library/intro)。

**完整规范**：[web/docs/test.md](./docs/test.md)（中文）。

> 使用 Vite+ 时，请用 `vp` 运行测试，例如 `npx vp test`。

```bash
pnpm -C web test
```

> 部分测试在 CI 与本地表现可能不一致，仅 CI 失败时可先重跑或反馈问题。

### 示例

- [index.spec.tsx](./app/components/base/action-button/__tests__/index.spec.tsx) — 组件测试示例

### 组件复杂度分析

```bash
pnpm analyze-component app/components/your-component/index.tsx
```

详见 [web/docs/test.md](./docs/test.md)。

## 前端规范文档

| 文档 | 说明 |
|------|------|
| [AGENTS.md](./AGENTS.md) | 工作流与状态管理 |
| [docs/lint.md](./docs/lint.md) | ESLint / 类型检查 |
| [docs/test.md](./docs/test.md) | 测试规范 |
| [docs/overlay.md](./docs/overlay.md) | 浮层组件 |

## 上游文档

产品能力与 API 说明见 <https://docs.dify.ai>。
