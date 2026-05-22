# 目录结构与项目生成规范

本章详细规范了本 Monorepo 项目的目录布局设计，以及如何通过 Nx CLI 脚手架生成新应用和共享库，避免手动复制造成配置混乱。

---

## 一、推荐最终目录结构

整个 Monorepo 使用统一的目录划分，所有的业务代码存放在 `apps` 或 `libs` 中：

```txt
enterprise-nx/
├─ apps/                               # 部署入口（尽量保持轻量，只编写启动与依赖装配）
│  ├─ web-admin/                       # 管理后台 React 应用
│  ├─ web-portal/                      # 用户端 React 应用
│  ├─ api-gateway/                     # NestJS API 网关 / BFF 服务
│  ├─ auth-service/                    # 认证授权微服务
│  ├─ user-service/                    # 用户微服务
│  ├─ order-service/                   # 订单微服务
│  ├─ notification-service/            # 通知微服务
│  └─ worker-service/                  # 异步任务/队列消费服务
│
├─ libs/                               # 核心业务逻辑与技术基建（高内聚、模块化）
│  ├─ shared/                          # 纯通用库（与业务完全解耦）
│  │  ├─ types/                        # 通用 TypeScript 类型
│  │  ├─ constants/                    # 全局常量
│  │  ├─ utils/                        # 通用工具函数
│  │  ├─ validation/                   # 通用数据校验
│  │  └─ errors/                       # 通用错误码与异常基类
│  │
│  ├─ contracts/                       # API 契约（定义跨服务、跨端接口）
│  │  ├─ api/                          # REST DTO / OpenAPI 定义
│  │  ├─ events/                       # 消息队列事件契约
│  │  ├─ commands/                     # CQRS 命令契约
│  │  └─ proto/                        # gRPC Protobuf 文件
│  │
│  ├─ frontend/                        # 前端共享基建库
│  │  ├─ ui/                           # 通用 UI 组件库
│  │  ├─ design-system/                # 主题、Design Tokens
│  │  ├─ hooks/                        # 前端公共 React Hooks
│  │  ├─ api-client/                   # 统一 HTTP 请求客户端 SDK
│  │  ├─ auth/                         # 前端鉴权与路由守卫
│  │  ├─ router/                       # 路由加载封装
│  │  ├─ state/                        # 共享状态管理
│  │  └─ observability/                # 前端监控埋点、Sentry 绑定
│  │
│  ├─ backend/                         # 后端共享基建库
│  │  ├─ core/                         # 后端通用核心类与拦截器
│  │  ├─ config/                       # 统一配置加载与 Zod 校验
│  │  ├─ logger/                       # 基于 Pino 的标准化 JSON 日志
│  │  ├─ observability/                # OpenTelemetry SDK 封装与 Metrics 暴露
│  │  ├─ database/                     # DB 连接池管理、事务包装与 Base Repository
│  │  ├─ redis/                        # Redis 客户端封装
│  │  ├─ queue/                        # BullMQ 任务队列封装
│  │  ├─ auth/                         # 后端认证拦截器与鉴权守卫
│  │  ├─ security/                     # 安全中间件配置（Helmet, CORS, 限流等）
│  │  ├─ http-client/                  # 服务间 HTTP/gRPC 调用客户端
│  │  ├─ event-bus/                    # 事件总线实现
│  │  ├─ idempotency/                  # 接口幂等性处理封装
│  │  ├─ audit-log/                    # 统一操作审计日志
│  │  └─ testing/                      # 后端测试工具与 Mock 库
│  │
│  ├─ domains/                         # 核心业务领域库（DDD 划分）
│  │  ├─ user/                         # 用户领域库
│  │  ├─ order/                        # 订单领域库
│  │  ├─ payment/                      # 支付领域库
│  │  └─ notification/                 # 通知领域库
│  │
│  └─ generated/                       # 自动生成代码目录
│     ├─ api-client/                   # 基于 OpenAPI 自动生成的客户端代码
│     └─ prisma/                       # Prisma 自动生成的客户端（可选）
│
├─ tools/                              # 工程与运维脚本
│  ├─ generators/                      # 自定义 Nx Generator 脚手架
│  ├─ scripts/                         # 运维与打包脚本
│  ├─ codemods/                        # 大规模代码重构/迁移脚本
│  └─ ai/                              # AI 托管开发约束规则与 Prompt 模板
│
├─ infra/                              # 部署与监控配置
│  ├─ docker/                          # 独立应用的 Dockerfile
│  ├─ compose/                         # 本地调试 Docker Compose 配置
│  ├─ k8s/                             # Kubernetes 部署清单
│  ├─ helm/                            # Helm 部署 charts
│  ├─ terraform/                       # IaC 基础设施清单
│  └─ observability/                   # 监控组件配置文件
│     ├─ otel-collector/
│     ├─ prometheus/
│     ├─ grafana/
│     ├─ loki/
│     └─ tempo/
│
├─ docs/                               # 项目架构与设计文档
├─ .github/workflows/                  # GitHub Actions CI/CD 流水线
├─ nx.json                             # Nx 核心配置文件
├─ package.json                        # Monorepo 依赖描述
├─ pnpm-workspace.yaml                 # pnpm 工作区定义
├─ tsconfig.base.json                  # 全局 TypeScript 基础配置
├─ eslint.config.js                    # ESLint 标准配置
├─ prettier.config.js                  # 代码格式化配置
├─ docker-compose.yml                  # 本地一键启动配置
└─ README.md                           # 工程说明
```

---

## 二、Nx 项目生成规范

所有应用（apps）和库（libs）的创建**必须**使用 Nx 官方 Generator 命令生成，绝对禁止手动拷贝、黏贴目录以防出现配置遗漏和路径映射错误。

### 1. 初始化 Monorepo 工作区

```bash
npx create-nx-workspace@latest enterprise-nx
```

_推荐选项：_

- **Package manager**: `pnpm`
- **Workspace type**: `integrated` (集成模式，便于跨项目依赖管理)

### 2. 生成 React 前端应用

首先引入 React 插件：

```bash
pnpm nx add @nx/react
```

生成具体应用：

```bash
# 生成后台管理端
pnpm nx g @nx/react:app web-admin --bundler=vite --style=scss --routing=true
# 生成用户端应用
pnpm nx g @nx/react:app web-portal --bundler=vite --style=scss --routing=true
```

### 3. 生成 NestJS 后端服务

首先引入 NestJS 插件（注意保持插件版本与本地 Nx 版本一致，避免版本冲突）：

```bash
pnpm nx add @nx/nest
```

生成具体微服务：

```bash
pnpm nx g @nx/nest:app api-gateway
pnpm nx g @nx/nest:app auth-service
pnpm nx g @nx/nest:app user-service
pnpm nx g @nx/nest:app order-service
pnpm nx g @nx/nest:app notification-service
pnpm nx g @nx/nest:app worker-service
```

### 4. 生成共享库 (Libraries)

#### 4.1 通用共享库

```bash
pnpm nx g @nx/js:lib shared-types --directory=libs/shared/types
pnpm nx g @nx/js:lib shared-utils --directory=libs/shared/utils
pnpm nx g @nx/js:lib shared-constants --directory=libs/shared/constants
pnpm nx g @nx/js:lib contracts-api --directory=libs/contracts/api
pnpm nx g @nx/js:lib contracts-events --directory=libs/contracts/events
```

#### 4.2 后端基础设施库

```bash
pnpm nx g @nx/js:lib backend-config --directory=libs/backend/config
pnpm nx g @nx/js:lib backend-logger --directory=libs/backend/logger
pnpm nx g @nx/js:lib backend-observability --directory=libs/backend/observability
pnpm nx g @nx/js:lib backend-database --directory=libs/backend/database
pnpm nx g @nx/js:lib backend-redis --directory=libs/backend/redis
pnpm nx g @nx/js:lib backend-auth --directory=libs/backend/auth
pnpm nx g @nx/js:lib backend-queue --directory=libs/backend/queue
```

#### 4.3 前端基础设施库

```bash
pnpm nx g @nx/react:lib frontend-ui --directory=libs/frontend/ui
pnpm nx g @nx/js:lib frontend-api-client --directory=libs/frontend/api-client
pnpm nx g @nx/js:lib frontend-auth --directory=libs/frontend/auth
pnpm nx g @nx/js:lib frontend-observability --directory=libs/frontend/observability
```

#### 4.4 业务领域库 (Domains)

```bash
pnpm nx g @nx/js:lib domain-user --directory=libs/domains/user
pnpm nx g @nx/js:lib domain-order --directory=libs/domains/order
pnpm nx g @nx/js:lib domain-payment --directory=libs/domains/payment
```

---

## 三、推荐 package.json 脚本

为了方便开发者快速上手，根目录的 `package.json` 应配置以下常用快捷指令：

```json
{
  "scripts": {
    "dev:web": "nx serve web-admin",
    "dev:api": "nx serve api-gateway",
    "build": "nx run-many -t build",
    "test": "nx run-many -t test",
    "lint": "nx run-many -t lint",
    "affected:lint": "nx affected -t lint",
    "affected:test": "nx affected -t test",
    "affected:build": "nx affected -t build",
    "graph": "nx graph",
    "format": "nx format:write",
    "typecheck": "nx run-many -t typecheck",
    "docker:compose": "docker compose up -d"
  }
}
```
