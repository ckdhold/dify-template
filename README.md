# Dify 脚手架模板

基于开源 [Dify](https://github.com/langgenius/dify) 的 **单体仓库脚手架**，用于快速启动 AI 应用 / B 端控制台类项目。在保留 Dify 工作流、RAG、Agent、模型管理等能力的前提下，提供统一的目录约定、Docker 部署与中文文档，便于团队二次开发。

> 本仓库由 Dify 上游 fork/同步而来，定位为 **模板项目**，而非官方 Dify 发行版。上游能力说明见 [Dify 官方文档](https://docs.dify.ai)。

## 这是什么

| 能力 | 说明 |
|------|------|
| AI 工作流 | 可视化编排与调试 |
| RAG 知识库 | 文档摄入、向量检索 |
| Agent | 工具调用与多步推理 |
| 模型管理 | 多 Provider 接入 |
| B 端控制台 | Next.js 管理界面 + Flask API |
| 容器化部署 | Docker Compose 一键启动 |

## 技术栈概览

| 层级 | 技术 |
|------|------|
| 前端 | Next.js、React、TypeScript、Tailwind、dify-ui |
| 后端 | Python 3.12、Flask、Celery、SQLAlchemy、Pydantic |
| 数据 | PostgreSQL、Redis、向量库（默认 Weaviate） |
| 部署 | Docker、Nginx |

详细说明见 [docs/zh-CN/脚手架指南.md](./docs/zh-CN/脚手架指南.md)。

## 快速开始（Docker）

**环境要求**：Docker、Docker Compose；建议 CPU ≥ 2 核、内存 ≥ 4 GiB。

```bash
cd docker
cp .env.example .env    # 首次需要
docker compose up -d
```

访问：

- 控制台（默认端口见 `docker/.env` 中 `EXPOSE_NGINX_PORT`，示例 **8765**）：`http://localhost:8765/install`
- API 直连（若已配置 `docker-compose.override.yaml`，示例 **9765**）：`http://localhost:9765`

## 源码开发（可选）

```bash
./dev/setup                  # 安装依赖、复制 env
./dev/start-docker-compose   # 中间件
./dev/start-api              # 后端
./dev/start-web              # 前端
./dev/start-worker           # 异步任务
```

详见 [api/README.md](./api/README.md)、[web/README.md](./web/README.md)。

## 目录结构

```
├── api/           # 后端（Flask + Celery）
├── web/           # 前端（Next.js）
├── docker/        # Docker Compose 与配置
├── packages/      # 共享包（dify-ui、contracts 等）
├── dify-agent/    # Agent 运行时
├── docs/zh-CN/    # 中文文档（脚手架说明）
├── dev/           # 本地开发脚本
└── e2e/           # 端到端测试
```

## 二次开发建议

1. **先读** [docs/zh-CN/脚手架指南.md](./docs/zh-CN/脚手架指南.md) 了解分层与扩展点。
2. **后端**：`controller → service → core`，见 `api/AGENTS.md`。
3. **前端**：页面在 `web/app/`，业务组件在 `web/app/components/`，见 `web/AGENTS.md`。
4. **配置**：Docker 环境变量在 `docker/.env`；前端本地配置 `web/.env.local`。
5. **与上游合并**：定期从 [langgenius/dify](https://github.com/langgenius/dify) 拉取更新，注意解决 `docker/`、`api/`、`web/` 冲突。

## 文档索引

| 文档 | 说明 |
|------|------|
| [docs/zh-CN/脚手架指南.md](./docs/zh-CN/脚手架指南.md) | 脚手架总览与开发流程 |
| [api/README.md](./api/README.md) | 后端环境与测试 |
| [web/README.md](./web/README.md) | 前端环境与测试 |
| [docker/README.zh-CN.md](./docker/README.zh-CN.md) | Docker 部署说明 |
| [AGENTS.md](./AGENTS.md) | AI / 贡献者约定（中文） |
| [web/docs/lint.md](./web/docs/lint.md) | 前端 Lint 规范（中文） |
| [web/docs/test.md](./web/docs/test.md) | 前端测试规范（中文） |
| [web/docs/overlay.md](./web/docs/overlay.md) | 浮层组件规范（中文） |

## 上游与许可

- 上游项目：[langgenius/dify](https://github.com/langgenius/dify)
- 许可证：遵循上游仓库 LICENSE（见仓库根目录 `LICENSE` 文件）

## 相关链接

- [Dify 官方文档](https://docs.dify.ai)
- [Dify 自托管安装](https://docs.dify.ai/getting-started/install-self-hosted)
