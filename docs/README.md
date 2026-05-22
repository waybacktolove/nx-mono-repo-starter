# 企业级 Nx Monorepo 生产项目架构规范 v2

欢迎来到本项目的架构设计与开发规范文档库。为了保证项目在可维护性、可扩展性、可观测性、可测试性、可部署性、可权限治理以及 AI 托管开发友好性上达到企业级生产标准，本项目的所有开发工作必须严格遵守以下规范。

---

## 核心生产级原则 (Critical Rules)

1. **依赖方向约束**：所有模块/项目依赖方向必须被 Nx tags + ESLint 强制约束，禁止越界依赖。
2. **默认可观测性**：所有服务必须默认集成并接入 logs、metrics 和 traces。
3. **接口契约化**：所有 API 必须契约化管理（OpenAPI-First / 共享 DTO / 版本化事件），禁止前后端通过口头约定接口。
4. **基础设施化**：所有配置、日志、权限、错误处理必须通过基础设施库统一封装，禁止业务层直接硬编码。
5. **官方脚手架**：所有新增 app 或 lib 必须通过 Nx generator 命令行生成，禁止手动复制/创建目录。

---

## 文档导航目录 (Documentation Index)

### 1. 架构总览与工程底座

- [定位与技术栈 (Positioning & Tech Stack)](./architecture/positioning-and-stack.md) — 最终架构定位、推荐技术栈与落地步骤。
- [目录结构与生成规范 (Directory & Generation)](./architecture/directory-and-generation.md) — Monorepo 最终目录设计、Nx 项目生成命令、推荐 package scripts。
- [模块边界与依赖治理 (Module Boundaries)](./architecture/module-boundaries.md) — Tags 设计、依赖规则、ESLint 边界配置。

### 2. 后端开发规范

- [后端服务生产模板 (NestJS Service Template)](./backend/service-template.md) — NestJS 目录标准、`main.ts` 初始化、响应/错误全局格式。
- [后端基础设施共享库 (Infrastructure Libs)](./backend/infrastructure-libs.md) — 统一配置、JSON 日志、数据库基类、认证机制、审计日志。
- [DDD 领域层架构设计 (DDD Domain Layer)](./backend/ddd-domain-layer.md) — 业务领域的轻量级 DDD 设计约束与依赖流向。
- [数据库迁移规范 (Database Migration)](./backend/database-migration.md) — 零停机生产数据库迁移（Expand-Migrate-Contract 模式）。

### 3. API 契约与前端规范

- [API 契约治理 (API & Event Contracts)](./contracts/api-and-events.md) — OpenAPI-First 生成、共享 DTO、版本化消息事件定义。
- [React 前端生产架构 (React Architecture)](./frontend/react-architecture.md) — 前端目录结构、Feature 设计、统一请求客户端、权限体系、前端可观测性。

### 4. 运维、安全与测试

- [生产级可观测性架构 (Observability)](./observability/monitoring-and-tracing.md) — OpenTelemetry 埋点、四大黄金指标、链路追踪 Trace 规范、Grafana 看板与告警。
- [安全生产与多租户设计 (Security & Tenants)](./security/standards.md) — 安全策略、RBAC/ABAC 权限模型、多租户（`tenantId`）隔离。
- [CI/CD、Docker 与 K8s 部署 (DevOps)](./devops/cicd-and-docker.md) — PR/Main 分支 affected 流水线、Dockerfile 模板、Kubernetes 探针与资源限制。
- [多维测试体系 (Testing Suite)](./testing/testing-suite.md) — 单元测试、集成测试、E2E 测试、契约与回归测试规范。

### 5. AI 托管开发规范

- [AI 开发规则与约束 (AI Rules)](./ai-development/rules.md) — 面向 AI 托管开发的编码约束、禁止操作、新增服务/功能标准流程。
