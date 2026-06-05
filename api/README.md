# Dify 脚手架 · 后端 API

本目录为基于 Dify 的 **Flask 后端**。包管理使用 [`uv`](https://docs.astral.sh/uv/)（v1.3.0 起替代 Poetry）。本地开发需安装 `uv` 与 `pnpm`。

详细分层与规范见 [AGENTS.md](./AGENTS.md)。

## 安装与启动

> 脚本路径相对于仓库根目录，可在任意目录执行。

1. **初始化**（复制环境变量并安装依赖）

   ```bash
   ./dev/setup
   ```

2. **检查配置**：`api/.env`、`web/.env.local`、`docker/middleware.env`（注意 `SECRET_KEY`）。

3. **启动中间件**（PostgreSQL / Redis / Weaviate）

   ```bash
   ./dev/start-docker-compose
   ```

4. **启动 API**（会自动执行迁移）

   ```bash
   ./dev/start-api
   ```

5. **启动前端**（见 [web/README.md](../web/README.md)）

   ```bash
   ./dev/start-web
   ```

   `./dev/setup` 与 `./dev/start-web` 会在仓库根 workspace 安装 JS 依赖，无需单独 `cd web && pnpm install`。

6. 浏览器访问 `http://localhost:3000` 完成初始化。

7. **启动 Worker**（异步与调度任务）

   ```bash
   ./dev/start-worker
   ```

8. **可选：Celery Beat**（定时任务）

   ```bash
   ./dev/start-beat
   ```

## 环境变量说明

> 当前后端与前端若部署在不同子域，需将 `COOKIE_DOMAIN` 设为站点顶级域（如 `example.com`），以便共享认证 Cookie。

- 在 `.env` 中生成 `SECRET_KEY`：

  Linux：

  ```bash
  sed -i "/^SECRET_KEY=/c\\SECRET_KEY=$(openssl rand -base64 42)" .env
  ```

  macOS：

  ```bash
  secret_key=$(openssl rand -base64 42)
  sed -i '' "/^SECRET_KEY=/c\\
  SECRET_KEY=${secret_key}" .env
  ```

## 测试

1. 安装开发与测试依赖

   ```bash
   cd api
   uv sync --group dev
   ```

2. 运行测试（本地通过 `pyproject.toml` 的 `tool.pytest_env` 模拟环境变量）

   ```bash
   cd api
   uv run pytest                           # 全部
   uv run pytest tests/unit_tests/         # 单元测试
   uv run pytest tests/integration_tests/  # 集成测试

   # 代码质量
   ./dev/reformat               # 格式化与 Lint
   uv run ruff check --fix ./   # 修复 Lint
   uv run ruff format ./        # 格式化
   uv run pyrefly check         # 类型检查
   ```

## 生成 TypeScript 类型桩

```bash
uv run dev/generate_swagger_specs.py --output-dir openapi
```

可使用 [openapi-to-typescript](https://jsontotable.org/openapi-to-typescript) 等工具转为 TypeScript 类型。

## 二次开发入口

| 类型 | 路径 |
|------|------|
| 新 API | `controllers/console/` |
| 业务逻辑 | `services/` |
| 领域能力 | `core/` |
| 异步任务 | `tasks/` |
| API Schema | 见 `controllers/API_SCHEMA_GUIDE.md` |
