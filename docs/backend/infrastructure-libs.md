# 后端基础设施共享库设计

为避免各个微服务重复开发技术基建，并产生不一致的实现，所有公共技术底座统一沉淀在 `libs/backend/` 下。业务服务只引入对应的 NestJS Module 即可，严禁在业务模块中自行封装。

---

## 1. 统一配置库 (`libs/backend/config`)

### 职责与原则

- **统一读取与验证**：在应用启动时，必须使用强类型 Schema 对所有相关的系统环境变量进行格式转换与强校验，检验失败直接进程崩溃退出，防止应用带着错误配置启动。
- **开发/测试/生产差异隔离**：屏蔽底层环境变量的命名差异，对外暴露类型安全的 Config Service。
- **脱敏**：对外打印配置时，敏感字段必须自动进行星号（`*`）脱敏。

### Zod 配置校验示例

```ts
import { z } from "zod";

export const envSchema = z.object({
  NODE_ENV: z.enum(["development", "test", "staging", "production"]),
  PORT: z.coerce.number().default(3000),
  DATABASE_URL: z.string().min(1, "DATABASE_URL 不能为空"),
  REDIS_URL: z.string().min(1, "REDIS_URL 不能为空"),
  JWT_SECRET: z.string().min(32, "JWT_SECRET 必须至少为 32 位"),
  OTEL_EXPORTER_OTLP_ENDPOINT: z.string().optional(),
});

export type EnvConfig = z.infer<typeof envSchema>;
```

---

## 2. 统一日志库 (`libs/backend/logger`)

### 职责与原则

- **JSON 结构化输出**：生产环境下所有日志必须输出为标准的 JSON 单行格式，便于 Loki 或 Elasticsearch 采集。
- **串联 Trace ID**：日志自动从上下文读取并在最外层注入当前的 `requestId` 与 OTel 的 `traceId` / `spanId`。
- **敏感字段黑名单**：在日志拦截器或格式化器（Pino Serializer）中，对特定字段值进行强力过滤脱敏。

### 日志标准字段定义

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

### 必须脱敏的敏感字段

- `password` / `pin`
- `token` / `accessToken` / `refreshToken` / `authorization` / `cookie`
- `idCard` (身份证号)
- `bankCard` (银行卡号)
- `phone` / `email` (可选择性根据业务脱敏部分内容)

---

## 3. 后端可观测库 (`libs/backend/observability`)

### 职责与原则

- **OpenTelemetry 初始化**：在 Node 引导的最前端注入 SDK，拦截底层 Node 内置及 HTTP、DB、Redis 等常用库的 Trace。
- **统一指标暴露**：封装 Prometheus 指标上报，并在后端容器启动后提供独立的 `/metrics` 抓取接口。
- _详细规范与黄金指标定义，请参阅：[可观测性规范](../observability/monitoring-and-tracing.md)_。

---

## 4. 后端认证授权库 (`libs/backend/auth`)

### 职责与原则

- **验证与分发**：支持全局 JWT 统一拦截验证与解析。
- **RBAC & ABAC 模型**：提供统一的 `@RequirePermissions` 等基于角色（Role）和权限（Permission）的装饰器。
- **微服务间鉴权**：封装服务间调用（BFF 到微服务，微服务到微服务）时的凭证传递与签名拦截器。
- **租户解析**：自动解析 HTTP 请求中的租户标识并注入到当前的上下文生命周期中，以防越权。

### 权限验证装饰器使用示例

```ts
@RequirePermissions('user:read')
@Get(':id')
findOne(@Param('id') id: string) {
  return this.userService.findOne(id);
}
```

---

## 5. 标准数据库库 (`libs/backend/database`)

### 职责与原则

- **统一事务管理**：提供基于类或者装饰器声明的自动事务回滚包装器。
- **统一 Repository 基类**：抽象出常规的增删改查、分页、软删除等逻辑。
- **慢查询日志**：连接池自带监控，SQL 执行时长超过预设阈值（例如 200ms）时自动触发告警级别日志输出。

### 统一审计字段 (Entities Fields)

所有的数据库表/实体，必须强制包含并维护以下审计字段，以实现生命周期追踪：

- `id`：主键（推荐 UUIDv7 或雪花 ID，避免自增 ID 泄露业务体量）
- `createdAt`：创建时间
- `updatedAt`：更新时间
- `deletedAt`：软删除标记时间（若有软删除需求）
- `createdBy`：创建人用户 ID
- `updatedBy`：更新人用户 ID
- `tenantId`：租户 ID (多租户隔离基础)
- `version`：乐观锁版本号（用以防止并发写冲突）

---

## 6. 统一操作审计库 (`libs/backend/audit-log`)

### 职责与原则

- **变更记录**：记录特定接口操作下数据的“变更前（before）”和“变更后（after）”快照，支持关键业务的溯源。
- **访问追踪**：自动获取当前操作者的 IP、User-Agent 以及请求环境。

### 审计日志输出格式示例

```json
{
  "actorId": "u_123",
  "action": "user.update",
  "resource": "user",
  "resourceId": "u_456",
  "before": { "name": "Jack", "status": "active" },
  "after": { "name": "Jack", "status": "disabled" },
  "ip": "127.0.0.1",
  "userAgent": "Mozilla/5.0 ... Chrome/...",
  "createdAt": "2026-05-22T00:00:00.000Z"
}
```
