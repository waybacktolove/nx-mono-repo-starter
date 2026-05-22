下面我把之前的方案进一步升级成一份**企业级 Nx Monorepo 生产项目架构规范 v2**。目标不是“能跑”，而是满足：

```txt
可维护
可扩展
可观测
可测试
可部署
可权限治理
可 AI 托管开发
可持续演进
```

Nx 官方支持通过 `@nx/nest` 管理 NestJS 应用和库，也支持通过 `@nx/enforce-module-boundaries` 做模块边界约束；CI 中可以用 `nx affected` 只执行受影响项目的构建、测试、lint，从而提升大型 monorepo 的工程效率。([Nx][1])

---

# 一、最终架构定位

这个项目不是单纯的：

```txt
React + NestJS 放在一个仓库
```

而是：

```txt
企业级 Nx Monorepo 工程平台
├─ 多 React 前端应用
├─ 多 NestJS 后端服务
├─ 共享领域模型
├─ 共享 API 契约
├─ 共享基础设施能力
├─ 统一认证授权
├─ 统一日志
├─ 统一链路追踪
├─ 统一指标监控
├─ 统一 CI/CD
├─ 统一 Docker/K8s 部署
└─ 统一 AI 开发约束
```

---

# 二、推荐技术栈 v2

## 1. Monorepo 工程层

```txt
Nx
pnpm
TypeScript
ESLint
Prettier
Husky
lint-staged
commitlint
changesets / semantic-release
```

## 2. 前端层

```txt
React
Vite
React Router
TanStack Query
Zustand / Jotai
React Hook Form
Zod
Sentry
OpenTelemetry Web
```

## 3. 后端层

```txt
NestJS
Fastify Adapter
Prisma / TypeORM
Redis
BullMQ
OpenTelemetry
Pino
Prometheus
Swagger / OpenAPI
JWT
RBAC / ABAC
```

## 4. 基础设施层

```txt
Docker
Docker Compose
Kubernetes
Helm
Nginx / Ingress
Prometheus
Grafana
Loki
Tempo / Jaeger
OpenTelemetry Collector
Sentry
```

OpenTelemetry JavaScript 官方文档已覆盖 Node.js 与浏览器侧的 telemetry 能力，Node.js getting started 页面也明确包含 traces、metrics 以及 logs 的采集方向。([OpenTelemetry][2])

---

# 三、推荐最终目录结构

```txt
enterprise-nx/
├─ apps/
│  ├─ web-admin/                       # 管理后台 React
│  ├─ web-portal/                      # 用户端 React
│  ├─ api-gateway/                     # NestJS API 网关 / BFF
│  ├─ auth-service/                    # 认证授权服务
│  ├─ user-service/                    # 用户服务
│  ├─ order-service/                   # 订单服务
│  ├─ notification-service/            # 通知服务
│  └─ worker-service/                  # 异步任务服务
│
├─ libs/
│  ├─ shared/
│  │  ├─ types/                        # 通用类型
│  │  ├─ constants/                    # 常量
│  │  ├─ utils/                        # 通用工具
│  │  ├─ validation/                   # 通用校验
│  │  └─ errors/                       # 通用错误码
│  │
│  ├─ contracts/
│  │  ├─ api/                          # REST DTO / OpenAPI 类型
│  │  ├─ events/                       # MQ 事件契约
│  │  ├─ commands/                     # CQRS 命令契约
│  │  └─ proto/                        # gRPC proto
│  │
│  ├─ frontend/
│  │  ├─ ui/                           # 通用 UI 组件
│  │  ├─ design-system/                # 主题、tokens
│  │  ├─ hooks/                        # 公共 hooks
│  │  ├─ api-client/                   # 前端请求 SDK
│  │  ├─ auth/                         # 前端权限
│  │  ├─ router/                       # 路由封装
│  │  ├─ state/                        # 状态管理
│  │  └─ observability/                # 前端监控、埋点、Sentry
│  │
│  ├─ backend/
│  │  ├─ core/                         # 后端核心能力
│  │  ├─ config/                       # 配置模块
│  │  ├─ logger/                       # Pino 日志
│  │  ├─ observability/                # OTel、metrics、tracing
│  │  ├─ database/                     # DB 连接、事务、迁移
│  │  ├─ redis/                        # Redis 模块
│  │  ├─ queue/                        # BullMQ / MQ 封装
│  │  ├─ auth/                         # 后端认证授权
│  │  ├─ security/                     # CORS、Helmet、限流
│  │  ├─ http-client/                  # 服务间调用
│  │  ├─ event-bus/                    # 事件总线
│  │  ├─ idempotency/                  # 幂等处理
│  │  ├─ audit-log/                    # 审计日志
│  │  └─ testing/                      # 测试工具
│  │
│  ├─ domains/
│  │  ├─ user/
│  │  │  ├─ domain/                    # 实体、值对象、领域服务
│  │  │  ├─ application/               # use case
│  │  │  ├─ infrastructure/            # repository 实现
│  │  │  └─ interface/                 # controller / resolver
│  │  ├─ order/
│  │  ├─ payment/
│  │  └─ notification/
│  │
│  └─ generated/
│     ├─ api-client/                   # OpenAPI 自动生成客户端
│     └─ prisma/                       # Prisma generated client，可选
│
├─ tools/
│  ├─ generators/                      # 自定义 Nx generator
│  ├─ scripts/                         # 工程脚本
│  ├─ codemods/                        # 代码迁移脚本
│  └─ ai/                              # AI 开发规则、prompt、任务模板
│
├─ infra/
│  ├─ docker/
│  ├─ compose/
│  ├─ k8s/
│  ├─ helm/
│  ├─ terraform/
│  └─ observability/
│     ├─ otel-collector/
│     ├─ prometheus/
│     ├─ grafana/
│     ├─ loki/
│     └─ tempo/
│
├─ docs/
│  ├─ architecture/
│  ├─ adr/                            # 架构决策记录
│  ├─ api/
│  ├─ deployment/
│  ├─ observability/
│  └─ ai-development/
│
├─ .github/workflows/
├─ nx.json
├─ package.json
├─ pnpm-workspace.yaml
├─ tsconfig.base.json
├─ eslint.config.js
├─ prettier.config.js
├─ docker-compose.yml
└─ README.md
```

---

# 四、Nx 项目生成规范

你之前提到希望严格按照 Nx 官方方式生成 `apps` 和 `libs`，所以不建议手动复制目录。

## 1. 初始化 Nx

```bash
npx create-nx-workspace@latest enterprise-nx
```

建议选择：

```txt
Package manager: pnpm
Workspace type: integrated
```

---

## 2. 添加 React 能力

```bash
pnpm nx add @nx/react
```

生成前端应用：

```bash
pnpm nx g @nx/react:app web-admin --bundler=vite --style=scss --routing=true
pnpm nx g @nx/react:app web-portal --bundler=vite --style=scss --routing=true
```

---

## 3. 添加 NestJS 能力

Nx 官方建议使用 `nx add @nx/nest` 安装 Nest 插件，并且插件版本需要和 Nx 版本保持一致，避免版本不一致带来的调试问题。([Nx][1])

```bash
pnpm nx add @nx/nest
```

生成后端服务：

```bash
pnpm nx g @nx/nest:app api-gateway
pnpm nx g @nx/nest:app auth-service
pnpm nx g @nx/nest:app user-service
pnpm nx g @nx/nest:app order-service
pnpm nx g @nx/nest:app notification-service
pnpm nx g @nx/nest:app worker-service
```

---

## 4. 生成共享库

```bash
pnpm nx g @nx/js:lib shared-types --directory=libs/shared/types
pnpm nx g @nx/js:lib shared-utils --directory=libs/shared/utils
pnpm nx g @nx/js:lib shared-constants --directory=libs/shared/constants
pnpm nx g @nx/js:lib contracts-api --directory=libs/contracts/api
pnpm nx g @nx/js:lib contracts-events --directory=libs/contracts/events
```

后端基础设施库：

```bash
pnpm nx g @nx/js:lib backend-config --directory=libs/backend/config
pnpm nx g @nx/js:lib backend-logger --directory=libs/backend/logger
pnpm nx g @nx/js:lib backend-observability --directory=libs/backend/observability
pnpm nx g @nx/js:lib backend-database --directory=libs/backend/database
pnpm nx g @nx/js:lib backend-redis --directory=libs/backend/redis
pnpm nx g @nx/js:lib backend-auth --directory=libs/backend/auth
pnpm nx g @nx/js:lib backend-queue --directory=libs/backend/queue
```

前端基础库：

```bash
pnpm nx g @nx/react:lib frontend-ui --directory=libs/frontend/ui
pnpm nx g @nx/js:lib frontend-api-client --directory=libs/frontend/api-client
pnpm nx g @nx/js:lib frontend-auth --directory=libs/frontend/auth
pnpm nx g @nx/js:lib frontend-observability --directory=libs/frontend/observability
```

领域库：

```bash
pnpm nx g @nx/js:lib domain-user --directory=libs/domains/user
pnpm nx g @nx/js:lib domain-order --directory=libs/domains/order
pnpm nx g @nx/js:lib domain-payment --directory=libs/domains/payment
```

---

# 五、模块边界治理：这是 Monorepo 成败关键

Nx 支持通过 tags 和 `@nx/enforce-module-boundaries` 限制项目之间的依赖关系，防止出现“前端依赖后端”“shared 反向依赖业务”等问题。([Nx][3])

## 1. 推荐 tag 设计

每个 project 配置 tags：

```json
{
  "tags": ["scope:backend", "type:app", "domain:user"]
}
```

建议维度：

```txt
scope:frontend
scope:backend
scope:shared
scope:contracts
scope:domain
scope:infra

type:app
type:feature
type:ui
type:data-access
type:util
type:contract
type:domain

domain:user
domain:order
domain:payment
domain:auth
domain:shared
```

---

## 2. 依赖方向

```txt
apps
 ↓
features / domains
 ↓
contracts
 ↓
shared
```

禁止：

```txt
shared 依赖 domains
contracts 依赖 backend
frontend 依赖 backend
backend 依赖 frontend
domain:user 直接依赖 domain:payment
apps 之间互相依赖
```

---

## 3. ESLint 边界示例

```js
// eslint.config.js
{
  files: ['*.ts', '*.tsx', '*.js', '*.jsx'],
  rules: {
    '@nx/enforce-module-boundaries': [
      'error',
      {
        enforceBuildableLibDependency: true,
        allow: [],
        depConstraints: [
          {
            sourceTag: 'scope:frontend',
            onlyDependOnLibsWithTags: [
              'scope:frontend',
              'scope:shared',
              'scope:contracts'
            ]
          },
          {
            sourceTag: 'scope:backend',
            onlyDependOnLibsWithTags: [
              'scope:backend',
              'scope:shared',
              'scope:contracts',
              'scope:domain'
            ]
          },
          {
            sourceTag: 'scope:domain',
            onlyDependOnLibsWithTags: [
              'scope:domain',
              'scope:shared',
              'scope:contracts'
            ]
          },
          {
            sourceTag: 'scope:contracts',
            onlyDependOnLibsWithTags: [
              'scope:shared',
              'scope:contracts'
            ]
          },
          {
            sourceTag: 'scope:shared',
            onlyDependOnLibsWithTags: ['scope:shared']
          }
        ]
      }
    ]
  }
}
```

---

# 六、后端服务生产模板

每个 NestJS 服务统一结构：

```txt
apps/user-service/
├─ src/
│  ├─ main.ts
│  ├─ app.module.ts
│  ├─ bootstrap/
│  │  ├─ setup-config.ts
│  │  ├─ setup-security.ts
│  │  ├─ setup-validation.ts
│  │  ├─ setup-swagger.ts
│  │  ├─ setup-logger.ts
│  │  └─ setup-observability.ts
│  ├─ health/
│  │  ├─ health.controller.ts
│  │  └─ health.module.ts
│  └─ modules/
│     └─ user/
│        ├─ user.module.ts
│        ├─ user.controller.ts
│        ├─ user.service.ts
│        └─ user.repository.ts
├─ Dockerfile
└─ project.json
```

---

## 1. main.ts 标准写法

```ts
import { NestFactory } from "@nestjs/core";
import { AppModule } from "./app.module";
import { setupSecurity } from "./bootstrap/setup-security";
import { setupValidation } from "./bootstrap/setup-validation";
import { setupSwagger } from "./bootstrap/setup-swagger";
import { setupLogger } from "./bootstrap/setup-logger";

async function bootstrap() {
  const app = await NestFactory.create(AppModule, {
    bufferLogs: true,
  });

  setupLogger(app);
  setupSecurity(app);
  setupValidation(app);
  setupSwagger(app);

  const port = Number(process.env.PORT || 3000);

  await app.listen(port, "0.0.0.0");
}

bootstrap();
```

---

## 2. 全局响应格式

```ts
{
  "code": 0,
  "message": "success",
  "data": {},
  "requestId": "req_xxx",
  "timestamp": "2026-05-22T00:00:00.000Z"
}
```

---

## 3. 全局错误格式

```ts
{
  "code": "USER_NOT_FOUND",
  "message": "User not found",
  "requestId": "req_xxx",
  "path": "/api/users/1",
  "timestamp": "2026-05-22T00:00:00.000Z"
}
```

---

# 七、后端基础库设计

## 1. `libs/backend/config`

职责：

```txt
统一读取环境变量
统一校验环境变量
支持 development / staging / production
支持敏感字段脱敏
启动时配置错误直接失败
```

推荐使用：

```txt
@nestjs/config
zod / joi
```

配置示例：

```ts
export const envSchema = z.object({
  NODE_ENV: z.enum(["development", "test", "staging", "production"]),
  PORT: z.coerce.number().default(3000),
  DATABASE_URL: z.string().min(1),
  REDIS_URL: z.string().min(1),
  JWT_SECRET: z.string().min(32),
  OTEL_EXPORTER_OTLP_ENDPOINT: z.string().optional(),
});
```

---

## 2. `libs/backend/logger`

职责：

```txt
统一 JSON 日志
统一 requestId
统一 traceId
统一错误堆栈
统一敏感字段脱敏
```

日志字段标准：

```json
{
  "level": "info",
  "service": "user-service",
  "env": "production",
  "version": "1.3.8",
  "requestId": "req_xxx",
  "traceId": "trace_xxx",
  "spanId": "span_xxx",
  "userId": "u_123",
  "method": "GET",
  "path": "/api/users",
  "statusCode": 200,
  "durationMs": 42
}
```

必须脱敏字段：

```txt
password
token
accessToken
refreshToken
authorization
cookie
idCard
bankCard
phone 可按业务部分脱敏
email 可按业务部分脱敏
```

---

## 3. `libs/backend/observability`

职责：

```txt
OpenTelemetry 初始化
Trace 拦截器
Metrics 模块
Prometheus /metrics
请求耗时统计
错误数量统计
DB 查询耗时统计
Redis 调用耗时统计
MQ 任务统计
```

建议指标：

```txt
http_requests_total
http_request_duration_seconds
http_request_errors_total
db_query_duration_seconds
redis_command_duration_seconds
queue_jobs_total
queue_jobs_failed_total
queue_waiting_jobs
nodejs_memory_usage_bytes
nodejs_event_loop_lag_seconds
```

---

## 4. `libs/backend/auth`

职责：

```txt
JWT 验证
Refresh Token
RBAC
ABAC
权限装饰器
多租户 tenantId 注入
服务间调用 token 校验
```

示例：

```ts
@RequirePermissions('user:read')
@Get(':id')
findOne(@Param('id') id: string) {
  return this.userService.findOne(id);
}
```

---

## 5. `libs/backend/database`

职责：

```txt
数据库连接
事务封装
Repository 基类
分页工具
软删除
审计字段
数据库迁移
慢查询日志
```

实体统一字段：

```txt
id
createdAt
updatedAt
deletedAt
createdBy
updatedBy
tenantId
version
```

---

## 6. `libs/backend/audit-log`

职责：

```txt
记录谁在什么时间做了什么
记录变更前后数据
记录 IP / User-Agent
记录操作结果
支持审计查询
```

审计日志示例：

```json
{
  "actorId": "u_123",
  "action": "user.update",
  "resource": "user",
  "resourceId": "u_456",
  "before": {},
  "after": {},
  "ip": "127.0.0.1",
  "userAgent": "Chrome",
  "createdAt": "2026-05-22T00:00:00.000Z"
}
```

---

# 八、领域层架构优化

建议每个复杂业务领域采用轻量 DDD：

```txt
libs/domains/user/
├─ src/
│  ├─ domain/
│  │  ├─ entities/
│  │  ├─ value-objects/
│  │  ├─ services/
│  │  └─ events/
│  ├─ application/
│  │  ├─ use-cases/
│  │  ├─ commands/
│  │  └─ queries/
│  ├─ infrastructure/
│  │  ├─ repositories/
│  │  └─ mappers/
│  ├─ interface/
│  │  ├─ controllers/
│  │  └─ dto/
│  └─ index.ts
```

---

## 推荐依赖方向

```txt
interface
   ↓
application
   ↓
domain

infrastructure 实现 application 定义的接口
```

核心原则：

```txt
domain 不依赖 NestJS
domain 不依赖数据库
domain 不依赖 Redis
domain 不依赖 HTTP
domain 只表达业务规则
```

这样后期拆微服务、改数据库、做单元测试都会更容易。

---

# 九、API 契约治理

企业级项目非常怕：

```txt
后端接口改了
前端不知道
上线才炸
```

所以必须做 API 契约治理。

---

## 方案一：OpenAPI 优先

后端：

```txt
NestJS Swagger 生成 OpenAPI JSON
```

前端：

```txt
根据 OpenAPI 生成 api-client
```

目录：

```txt
libs/contracts/api
libs/generated/api-client
```

CI 中增加：

```bash
pnpm nx run api-gateway:generate-openapi
pnpm nx run frontend-api-client:generate
pnpm nx affected -t typecheck
```

---

## 方案二：共享 DTO

适合内部系统快速开发：

```txt
libs/contracts/api/src/user
├─ create-user.dto.ts
├─ update-user.dto.ts
├─ user-response.dto.ts
└─ index.ts
```

注意：

```txt
DTO 可以共享
Service 不共享
Repository 不共享
Controller 不共享
```

---

## 方案三：事件契约

```txt
libs/contracts/events/
├─ user-created.event.ts
├─ order-paid.event.ts
├─ payment-failed.event.ts
└─ index.ts
```

事件必须版本化：

```ts
export interface UserCreatedV1Event {
  eventName: "user.created";
  eventVersion: 1;
  eventId: string;
  occurredAt: string;
  payload: {
    userId: string;
    email: string;
  };
}
```

---

# 十、React 前端生产架构

## 1. 应用目录

```txt
apps/web-admin/
├─ src/
│  ├─ app/
│  │  ├─ App.tsx
│  │  ├─ providers.tsx
│  │  ├─ router.tsx
│  │  └─ error-boundary.tsx
│  ├─ pages/
│  │  ├─ dashboard/
│  │  ├─ users/
│  │  └─ login/
│  ├─ features/
│  │  ├─ auth/
│  │  ├─ user-management/
│  │  └─ dashboard/
│  ├─ layouts/
│  ├─ assets/
│  └─ main.tsx
```

---

## 2. feature 结构

```txt
features/user-management/
├─ components/
├─ hooks/
├─ api/
├─ schemas/
├─ stores/
├─ pages/
└─ index.ts
```

---

## 3. 前端请求规范

统一从 `libs/frontend/api-client` 发请求：

```ts
apiClient.get("/users", {
  headers: {
    "x-request-id": requestId,
    traceparent,
  },
});
```

禁止在页面里到处写：

```ts
fetch(...)
axios(...)
```

---

## 4. 前端权限

权限分三层：

```txt
路由权限
菜单权限
按钮权限
```

示例：

```tsx
<Permission permission="user:create">
  <Button>新增用户</Button>
</Permission>
```

---

## 5. 前端可观测

必须采集：

```txt
页面 JS 错误
接口错误
接口耗时
白屏错误
路由切换耗时
Web Vitals
用户关键行为
前后端 traceId 串联
```

---

# 十一、生产级可观测性架构

这部分是你要求的重点：**一定是生产级可观测**。

完整链路：

```txt
React / NestJS
   ↓
OpenTelemetry SDK
   ↓
OTel Collector
   ↓
├─ Tempo / Jaeger       链路追踪
├─ Prometheus           指标
├─ Loki                 日志
├─ Grafana              看板
└─ Sentry               错误监控
```

---

## 1. 每个后端服务必须暴露

```txt
GET /health/live
GET /health/ready
GET /metrics
GET /version
```

---

## 2. 必须监控的黄金指标

### HTTP 指标

```txt
QPS
错误率
平均响应时间
P95
P99
状态码分布
慢接口 Top N
```

### 数据库指标

```txt
连接池数量
慢查询
查询耗时
事务失败次数
死锁次数
```

### Redis 指标

```txt
连接状态
命令耗时
缓存命中率
缓存穿透数量
```

### 队列指标

```txt
等待任务数
处理中任务数
失败任务数
重试次数
死信队列数量
消费延迟
```

### Node.js 运行时指标

```txt
内存使用
CPU 使用
Event Loop Lag
GC 时间
进程重启次数
```

---

## 3. Trace 规范

每个请求必须形成链路：

```txt
web-admin
  → api-gateway
    → auth-service
    → user-service
      → database
      → redis
      → queue
```

必须透传：

```txt
traceparent
x-request-id
x-user-id
x-tenant-id
```

---

## 4. Dashboard 必备面板

```txt
服务总览
接口错误率
接口 P95/P99
慢接口排行
数据库慢查询
Redis 慢命令
队列积压
异常 Top N
用户端错误
服务依赖拓扑
```

---

## 5. 告警规则

必须配置：

```txt
5xx 错误率 > 1%
P95 延迟 > 1s
服务实例不可用
数据库连接池耗尽
Redis 不可用
队列积压超过阈值
任务失败率异常
内存持续升高
磁盘空间不足
```

---

# 十二、安全生产规范

## 1. 后端安全

```txt
Helmet
CORS 白名单
Rate Limit
JWT 过期控制
Refresh Token 轮换
密码 hash
敏感字段脱敏
SQL 注入防护
XSS 防护
CSRF 按场景处理
上传文件类型限制
上传文件大小限制
```

---

## 2. 权限体系

推荐：

```txt
认证 Authentication
授权 Authorization
租户隔离 Tenant Isolation
数据权限 Data Permission
操作审计 Audit Log
```

权限模型：

```txt
User
 ↓
Role
 ↓
Permission
 ↓
Resource + Action
```

示例：

```txt
user:create
user:read
user:update
user:delete
order:approve
order:refund
```

---

## 3. 多租户设计

如果是 SaaS 或企业管理平台，建议从一开始就内置：

```txt
tenantId
```

所有核心表都带：

```txt
tenant_id
```

所有查询必须自动注入 tenant 条件。

---

# 十三、CI/CD 生产流水线

Nx affected 在 CI 中需要设置 base 和 head，例如官方文档给出的方式是使用 `nx affected -t build --base=origin/main --head=$PR_BRANCH_NAME` 这类命令来只运行受影响任务。([Nx][4])

## PR 阶段

```txt
1. install dependencies
2. format check
3. lint affected
4. typecheck affected
5. unit test affected
6. build affected
7. e2e affected
8. docker build affected
9. security scan
10. preview deploy
```

示例：

```bash
pnpm nx affected -t lint --base=origin/main --head=HEAD
pnpm nx affected -t test --base=origin/main --head=HEAD
pnpm nx affected -t typecheck --base=origin/main --head=HEAD
pnpm nx affected -t build --base=origin/main --head=HEAD
```

---

## Main 分支

```txt
1. install
2. full validation
3. build affected apps
4. docker build
5. docker push
6. deploy staging
7. smoke test
8. approval
9. deploy production
10. post-deploy verification
```

---

## 发布策略

建议：

```txt
前端：灰度 / CDN 版本回滚
后端：滚动发布 / 蓝绿发布 / 金丝雀发布
数据库：向前兼容迁移
配置：ConfigMap / Secret
```

---

# 十四、Docker 规范

每个 app 独立 Dockerfile：

```txt
apps/user-service/Dockerfile
apps/api-gateway/Dockerfile
apps/web-admin/Dockerfile
```

NestJS Dockerfile 示例：

```dockerfile
FROM node:22-alpine AS deps
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN corepack enable && pnpm install --frozen-lockfile

FROM node:22-alpine AS builder
WORKDIR /app
COPY . .
COPY --from=deps /app/node_modules ./node_modules
RUN corepack enable && pnpm nx build user-service

FROM node:22-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/dist/apps/user-service ./
COPY --from=builder /app/node_modules ./node_modules
CMD ["node", "main.js"]
```

---

# 十五、Kubernetes 部署规范

每个服务：

```txt
Deployment
Service
ConfigMap
Secret
HorizontalPodAutoscaler
PodDisruptionBudget
ServiceMonitor
Ingress / Gateway
```

后端服务必须设置：

```yaml
readinessProbe:
  httpGet:
    path: /health/ready
    port: 3000

livenessProbe:
  httpGet:
    path: /health/live
    port: 3000
```

资源限制：

```yaml
resources:
  requests:
    cpu: 100m
    memory: 256Mi
  limits:
    cpu: 1000m
    memory: 1024Mi
```

---

# 十六、数据库迁移规范

生产数据库迁移必须遵守：

```txt
禁止直接删字段
禁止直接改字段类型
新增字段先 nullable
代码兼容新旧字段
先发布兼容代码
再迁移数据
最后清理旧字段
```

推荐流程：

```txt
expand
migrate
contract
```

例如：

```txt
1. 新增 new_name 字段
2. 代码同时写 name 和 new_name
3. 后台迁移历史数据
4. 代码改为读 new_name
5. 删除旧 name 字段
```

---

# 十七、测试体系

## 1. 单元测试

```txt
libs/shared
libs/domains
libs/backend/core
```

重点测业务规则。

---

## 2. 集成测试

```txt
数据库
Redis
队列
外部 API
```

---

## 3. E2E 测试

```txt
登录
创建用户
权限校验
订单流程
支付回调
```

---

## 4. 契约测试

```txt
OpenAPI 是否变化
事件结构是否兼容
前端 SDK 是否可生成
```

---

## 5. 回归测试

```txt
核心业务流程必须自动化
```

---

# 十八、AI 托管开发友好设计

你这个架构如果后续要投喂给 Codex / Claude / Cursor，必须额外加 AI 约束，否则 AI 很容易乱改目录。

建议增加：

```txt
docs/ai-development/
├─ project-overview.md
├─ architecture-rules.md
├─ module-boundaries.md
├─ coding-standards.md
├─ generate-service-guide.md
├─ generate-feature-guide.md
├─ observability-rules.md
└─ forbidden-actions.md
```

---

## 1. AI 必须遵守的规则

```txt
不要手动创建 Nx app，必须使用 nx generator
不要让 frontend 依赖 backend
不要让 shared 依赖业务模块
不要绕过 contracts 写接口类型
不要在页面组件直接写 axios
不要在业务代码中直接 process.env
不要打印敏感信息
不要跳过测试
不要修改架构边界规则
```

---

## 2. AI 新增后端服务流程

```txt
1. 使用 nx generator 创建 app
2. 添加 project tags
3. 接入 config
4. 接入 logger
5. 接入 observability
6. 添加 health endpoints
7. 添加 Dockerfile
8. 添加 k8s manifest
9. 添加 CI target
10. 添加 README
```

---

## 3. AI 新增业务功能流程

```txt
1. 先修改 contracts
2. 再修改 domain
3. 再修改 backend application
4. 再修改 controller
5. 再生成前端 api-client
6. 再修改 frontend feature
7. 添加测试
8. 添加文档
```

---

# 十九、推荐 package scripts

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

---

# 二十、推荐落地顺序

不要一上来就把所有微服务都拆出来。建议分阶段。

## 阶段一：工程底座

```txt
Nx workspace
React app
NestJS api-gateway
shared libs
contracts libs
eslint boundaries
docker compose
```

## 阶段二：生产基础设施

```txt
config
logger
observability
health check
metrics
error handling
auth
database
redis
```

## 阶段三：业务模块

```txt
user domain
auth domain
order domain
notification domain
```

## 阶段四：CI/CD

```txt
affected lint
affected test
affected build
docker build
staging deploy
production deploy
```

## 阶段五：可观测闭环

```txt
Grafana dashboard
Sentry
Loki logs
Tempo traces
Prometheus alerts
```

## 阶段六：AI 托管开发

```txt
AI rules
architecture docs
module templates
service templates
feature templates
forbidden actions
```

---

# 二十一、我建议你的最终架构结论

你的企业级 Nx Monorepo 最终应该长这样：

```txt
apps 只负责部署入口
libs/shared 放纯通用能力
libs/contracts 放前后端契约
libs/frontend 放前端基础设施
libs/backend 放后端基础设施
libs/domains 放业务领域
infra 放部署和监控
docs 放架构和 AI 开发规范
tools 放生成器和工程脚本
```

最重要的 5 个生产级原则：

```txt
1. 所有依赖方向必须被 Nx tags + ESLint 强制约束
2. 所有服务必须默认接入 logs / metrics / traces
3. 所有 API 必须契约化，不能前后端口头约定
4. 所有配置、日志、权限、错误处理必须基础设施化
5. 所有新增 app/lib 必须通过 Nx generator 创建
```

你可以把这套架构理解为：

```txt
Nx 负责工程治理
NestJS 负责后端服务
React 负责前端应用
Contracts 负责接口稳定
Observability 负责生产可见性
CI/CD 负责持续交付
Docs + AI Rules 负责 AI 托管开发可控
```

[1]: https://nx.dev/docs/technologies/node/nest/introduction?utm_source=chatgpt.com "Nest.js Plugin for Nx"
[2]: https://opentelemetry.io/docs/languages/js/getting-started/nodejs/?utm_source=chatgpt.com "Node.js"
[3]: https://nx.dev/docs/features/enforce-module-boundaries?utm_source=chatgpt.com "Enforce Module Boundaries"
[4]: https://nx.dev/docs/features/ci-features/affected?utm_source=chatgpt.com "Run Only Tasks Affected by a PR"
