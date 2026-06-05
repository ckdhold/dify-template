# AGENTS.md（脚手架 · 中文）

## 项目概述

本仓库是基于 **Dify** 的 **脚手架模板**，用于 LLM 应用与 AI 中台类项目的二次开发。核心能力包括：Agent 工作流、RAG、模型管理、B 端控制台。

代码结构：

| 目录 | 说明 |
|------|------|
| `api/` | 后端 API（Python Flask，DDD 分层） |
| `web/` | 前端（Next.js + TypeScript + React） |
| `docker/` | Docker Compose 部署 |
| `dify-agent/` | Agent 相关后端 |
| `docs/zh-CN/` | 中文脚手架文档 |

人类开发者请先阅读 [docs/zh-CN/脚手架指南.md](./docs/zh-CN/脚手架指南.md)。

## 后端工作流

- 细节见 `api/AGENTS.md`
- 命令：`uv run --project api <command>`
- 集成测试主要在 CI 运行，本地不强制跑全量 Docker 集成

## 前端工作流

- 细节见 `web/AGENTS.md`
- 依赖在仓库根目录 `pnpm install`，脚本在 `web/` 下执行

## 测试与质量

- TDD：红 → 绿 → 重构
- 后端：`pytest`，Arrange-Act-Assert
- 强类型：避免 `Any`，Python 用类型注解，TS 避免 `any`
- 代码应自解释；注释只写非显而易见的意图

## 语言与风格

- **Python**：函数/属性带类型；已知结构的字典优先 `TypedDict`
- **TypeScript**：严格模式；`pnpm lint:fix` + `pnpm type-check`
- **用户可见文案**：放在 `web/i18n/en-US/`（及对应语言包），不要硬编码中文/英文到组件（除非项目明确要求仅中文）

## 通用实践

- 优先修改现有文件；除非用户要求，不新增零散文档
- 构造函数注入依赖，保持分层边界
- 领域异常在 `services/errors`、`core/errors` 定义，在 controller 转 HTTP

## 项目约定

- 后端：DDD + Clean Architecture；异步任务经 Celery + Redis
- 前端：浮层只用 `@langgenius/dify-ui/*`（见 `web/docs/overlay.md`）
- 脚手架定制：新业务放 `services/`、`web/app/components/`、`web/features/`，避免改 core 除非必要

## 文档索引（中文）

- [docs/zh-CN/脚手架指南.md](./docs/zh-CN/脚手架指南.md)
- [api/README.md](./api/README.md)
- [web/README.md](./web/README.md)
- [web/docs/test.md](./web/docs/test.md)
- [web/docs/lint.md](./web/docs/lint.md)
