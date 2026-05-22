# API 契约与事件治理

大中型项目中最容易遇到“后端接口偷偷修改，前端不知情导致线上崩溃”的痛点。我们必须通过严格的契约模式将跨端、跨服务接口定义进行闭环管理。

---

## 方案一：OpenAPI 优先 (推荐)

前后端开发通过 OpenAPI JSON/YAML 进行物理隔离与契约绑定：

### 1. 结构与生成目录

- **后端**：使用 NestJS Swagger 模块，通过注解在构建时或者启动时自动生成 `openapi.json` 描述文件。
- **前端**：前端不手写请求函数，而是基于 `openapi.json` 自动生成前端请求 API SDK。
- **目录结构**：
  - `libs/contracts/api`：放置导出的 Swagger JSON 契约。
  - `libs/generated/api-client`：自动生成的 React Query hooks / Axios 客户端代码，前端业务直接引入即可。

### 2. CI 流程校验约束

在 CI 合并 PR 前，必须强制运行以下校验：

```bash
# 1. 编译后端，生成最新的 OpenAPI 规范文件
pnpm nx run api-gateway:generate-openapi
# 2. 重新编译生成前端 api-client 客户端 SDK
pnpm nx run frontend-api-client:generate
# 3. 运行 affected 强类型校验。如果有字段更动导致前端调用报错，此处将构建失败
pnpm nx affected -t typecheck
```

---

## 方案二：共享 DTO 模式 (轻量级/快速起步)

在 Monorepo 的集成工作区中，如果希望快速敏捷开发内部系统，可以使用物理共享 DTO 的方式进行类型绑定：

### 1. 目录架构

```txt
libs/contracts/api/src/user/
├─ create-user.dto.ts                  # 新增用户请求参数 DTO (使用 class-validator)
├─ update-user.dto.ts                  # 更新用户请求参数 DTO
├─ user-response.dto.ts                # 接口返回的统一响应对象类型
└─ index.ts
```

### 2. 边界约束

- **只共享契约**：DTO 和类型接口（interfaces）可以放在 `libs/contracts/api` 下由前后端共同引用。
- **禁止泄露实现**：后端业务具体的 Controller、Service、Repository 绝对禁止导出到 `contracts` 共享区，只允许暴露纯粹的入参及出参模型。

---

## 方案三：事件契约 (异步消息队列 MQ)

当服务间采用异步消息（例如 BullMQ、Kafka、RabbitMQ 等）进行通信时，事件的 Payload 格式必须进行强版本化和格式契约约束：

### 1. 契约目录结构

```txt
libs/contracts/events/
├─ user-created.event.ts               # 用户创建事件契约
├─ order-paid.event.ts                 # 订单支付事件契约
├─ payment-failed.event.ts             # 支付失败事件契约
└─ index.ts
```

### 2. 事件强版本化示例 (Versioning)

事件的 Payload 结构一旦定型发布，后续演进如果含有破坏性更动，必须通过发布新版本（如 `V2`）或者保留老版本兼容处理，绝对禁止在不更新版本号的前提下修改已有字段的类型或删除字段。

```ts
export interface UserCreatedV1Event {
  eventName: "user.created"; // 事件唯一名
  eventVersion: 1; // 事件大版本号
  eventId: string; // 幂等去重 ID
  occurredAt: string; // 触发 ISO 时间戳
  payload: {
    userId: string;
    email: string;
  };
}
```

- **幂等 ID**：消费者在接收到事件后，必须根据 `eventId` 在 Redis/DB 中进行防重幂等校验，防止消息重复消费带来的业务问题。
