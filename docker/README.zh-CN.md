# Docker 部署说明（脚手架）

本目录用于通过 Docker Compose 部署基于 Dify 的脚手架项目。下文为中文摘要；变量细节以 `.env.example` 与 `docker-compose.yaml` 为准。

## 更新要点

- **Certbot 容器**：`docker-compose.yaml` 含 SSL 证书自动续期，详见 `certbot/README.md`。
- **环境变量**：必备项在 `.env.example`；本地值写在 `.env`，跨部署持久化。
- **向量库**：同一 Compose 文件管理多种向量库，通过 `.env` 中 `VECTOR_STORE` 切换（如 `weaviate`、`milvus`）。

## 快速部署

**前置**：已安装 Docker 与 Docker Compose。

```bash
cd docker
cp .env.example .env
# 按需修改 .env（端口、密钥等）
docker compose up -d
```

指定向量库：在 `.env` 设置 `VECTOR_STORE`，可选值见 `envs/vectorstores/`。

### 脚手架常用端口

在 `.env` 中可自定义对外端口，例如：

- `EXPOSE_NGINX_PORT=8765` — 浏览器访问控制台（Nginx）
- 若使用 `docker-compose.override.yaml` 映射 API：`9765:5001` — API 直连

访问初始化：`http://localhost:<NGINX端口>/install`。

## 仅启动中间件（源码开发）

```bash
cd docker
cp envs/middleware.env.example middleware.env
docker compose --env-file middleware.env -f docker-compose.middleware.yaml -p dify up -d
```

默认加载 `COMPOSE_PROFILES=${DB_TYPE:-postgresql},weaviate`，一般无需额外 `--profile`。

然后在仓库根目录：

```bash
./dev/start-api
./dev/start-web
```

## 环境文件说明

| 文件 | 用途 |
|------|------|
| `.env.example` | 默认 Compose 启动必备变量模板 |
| `.env` | 本地实际配置（从 example 复制后修改） |
| `envs/*.env.example` | 可选高级配置（按主题分组） |

Compose 会读取 `envs/*.env`（若存在），最后读取 `.env`，**`.env` 优先**。

### 重要变量（节选）

- **URL**：`CONSOLE_API_URL`、`CONSOLE_WEB_URL`、`APP_API_URL`、`APP_WEB_URL`、`NEXT_PUBLIC_SOCKET_URL`、`ENDPOINT_URL_TEMPLATE`
- **内部 API**：`SERVER_CONSOLE_API_URL`（web 容器访问 api，默认 `http://api:5001`）
- **安全**：`SECRET_KEY`（会话/JWT/文件 URL 签名）
- **数据库**：`DB_*`
- **Redis**：`REDIS_*`
- **向量库**：`VECTOR_STORE` 及对应 `WEAVIATE_*`、`MILVUS_*` 等
- **CORS**：`WEB_API_CORS_ALLOW_ORIGINS`、`CONSOLE_CORS_ALLOW_ORIGINS`
- **可观测**：`ENABLE_OTEL`、`OTLP_BASE_ENDPOINT`（见 `envs/core-services/shared.env`）

完整列表见 `.env.example` 与各 `envs/*.env.example`。

## SSL 与 OpenTelemetry

- SSL：见 `certbot/README.md`
- OTEL：复制 `envs/core-services/shared.env.example` → `shared.env`，设置 `ENABLE_OTEL=true` 等

## 环境变量同步（升级时）

升级上游后，`.env.example` 可能新增变量。若维护完整 `.env`，可使用 `dify-env-sync.sh` **单向**从 example 合并新键，**不覆盖**已有自定义值：

```bash
chmod +x dify-env-sync.sh
./dify-env-sync.sh
```

备份在 `env-backup/` 目录。

## 从旧版 docker-legacy 迁移

1. 熟悉新 `.env` 与 Compose 结构。
2. 将旧版 `docker-compose.yaml`、nginx、squid 等定制迁移到 `.env` 或对应配置文件。
3. 备份并迁移数据库、缓存数据。

## 常用命令

```bash
docker compose ps
docker compose logs -f api
docker compose restart web
docker compose down
```

## 相关文档

- [仓库 README](../README.md)
- [脚手架指南](../docs/zh-CN/脚手架指南.md)
- [Dify 自托管文档](https://docs.dify.ai/getting-started/install-self-hosted)

英文版说明见同目录 [README.md](./README.md)。
