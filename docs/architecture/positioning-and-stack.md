# 最终架构定位与推荐技术栈

本章介绍本企业级 Nx Monorepo 工程平台的架构定位、整体技术选型以及落地演进路线。

---

## 一、最终架构定位

本项目并非简单的 “React + NestJS 放在同一个仓库的脚手架”，而是一个**企业级 Monorepo 工程平台**，涵盖多应用与共享设施的有机结合：

```txt
企业级 Nx Monorepo 工程平台
├─ 多 React 前端应用（web-admin, web-portal 等）
├─ 多 NestJS 后端服务（api-gateway, auth-service 等）
├─ 共享领域模型（domains/user, domains/order 等）
├─ 共享 API 契约（contracts/api, contracts/events 等）
├─ 共享基础设施能力（backend-config, backend-logger 等）
├─ 统一认证授权（JWT + RBAC/ABAC）
├─ 统一日志采集（Pino + Loki）
├─ 统一链路追踪（OTel + Tempo/Jaeger）
├─ 统一指标监控（Prometheus + Grafana）
├─ 统一 CI/CD 流水线（Nx Affected）
├─ 统一 Docker/K8s 部署（Dockerfile + Helm/K8s manifests）
└─ 统一 AI 开发约束（AI Rules & Guidelines）
```

---

## 二、推荐技术栈 v2

### 1. Monorepo 工程层

- **管理引擎**：[Nx](https://nx.dev/) (集成模式)
- **包管理器**：pnpm (配合 pnpm-workspace.yaml)
- **核心语言**：TypeScript
- **代码规范**：ESLint (Flat Config V9+)、Prettier
- **提交流水线**：Husky、lint-staged、commitlint
- **版本发布**：changesets 或 semantic-release

### 2. 前端层

- **基础框架**：React
- **构建工具**：Vite
- **路由管理**：React Router
- **状态管理**：Zustand / Jotai
- **异步请求**：TanStack Query (React Query)
- **表单处理**：React Hook Form
- **数据校验**：Zod
- **错误收集**：Sentry
- **可观测性**：OpenTelemetry Web SDK

### 3. 后端层

- **基础框架**：NestJS
- **网络底层**：Fastify Adapter (提升吞吐量)
- **持久化**：Prisma 或 TypeORM
- **缓存与队列**：Redis、BullMQ
- **可观测性**：OpenTelemetry JS SDK、Pino (日志)、Prometheus (指标)
- **接口规范**：Swagger / OpenAPI
- **认证授权**：JWT、RBAC / ABAC 鉴权拦截器

### 4. 基础设施与监控

- **容器化**：Docker、Docker Compose
- **编排部署**：Kubernetes、Helm
- **网关与反向代理**：Nginx / Ingress
- **监控看板**：Grafana
- **指标采集**：Prometheus
- **日志系统**：Loki
- **链路追踪**：Tempo / Jaeger
- **可观测性收集器**：OpenTelemetry Collector
- **错误收集**：Sentry

---

## 三、推荐落地顺序

为避免一次性铺开导致工程复杂度过高，建议分阶段逐步落地：

### 阶段一：工程底座

- 搭建 Nx Integrated Workspace
- 初始化 React 前端应用
- 初始化 NestJS api-gateway BFF 服务
- 建立 shared 及 contracts 共享库
- 部署 ESLint module boundaries 限制规则
- 配置基础本地 Docker Compose 运行环境

### 阶段二：生产基础设施

- 落地后端通用基础库：config 校验、logger (Pino)
- 引入 observability 库支持健康检查 (health check) 与 metrics 暴露
- 搭建全局错误拦截与处理机制
- 实现通用 auth、database 以及 redis 连接层

### 阶段三：业务领域

- 编写用户核心领域库 (user domain)
- 落地认证领域服务 (auth domain)
- 搭建订单与支付领域 (order/payment domain)
- 落地通知服务领域 (notification domain)

### 阶段四：CI/CD

- 配置 PR 阶段 affected 任务校验 (lint, test, typecheck, build)
- 配置 Main 分支全量验证及 Docker 镜像自动化构建与推送
- 实现 Staging 灰度部署与 Production 生产滚动发布

### 阶段五：可观测性闭环

- 部署统一的 OpenTelemetry Collector
- 接入 Grafana Dashboards，配置 Prometheus 指标告警
- 接入 Loki 日志聚合与 Tempo 链路追踪
- 绑定 Sentry 异常实时报警

### 阶段六：AI 托管开发

- 沉淀 AI Rules 规范文件
- 编写工程生成与修改模版
- 沉淀架构违规自动拦截与校验规则

---

## 四、最终架构结论

1. **apps 只负责部署入口**：应用中尽量不包含具体的业务逻辑，业务逻辑沉淀到 `libs` 中。
2. **libs/shared 保持纯净**：只存放与业务完全解耦的通用工具、类型定义和基础设施封装。
3. **libs/contracts 规范契约**：所有跨服务、跨端的交互接口和消息定义必须在此定义。
4. **libs/frontend/backend 统一规范**：沉淀前/后端的技术基建（如配置、日志、请求客户端、UI 组件等）。
5. **libs/domains 承载核心业务**：以高内聚、低耦合的领域模型（Domains）存放业务规则。
