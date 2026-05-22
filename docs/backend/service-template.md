# 后端服务生产模板规范

每个后端的 NestJS 微服务或 BFF 均必须遵守一套严谨的目录结构与引导（Bootstrap）逻辑，以确保项目的标准化、高可观测性以及统一的响应/错误交互格式。

---

## 一、每个 NestJS 服务统一结构

后端服务的目录结构必须采用如下结构，其中只保留入口装配，具体的业务核心逻辑建议从 `libs/domains` 或 `libs/backend` 中以 NestJS 模块的方式引入：

```txt
apps/[service-name]/
├─ src/
│  ├─ main.ts                          # 唯一的引导入口文件
│  ├─ app.module.ts                    # 根模块，只负责组装业务域模块与全局拦截器
│  ├─ bootstrap/                       # 引导初始化模块化逻辑
│  │  ├─ setup-config.ts               # 环境变量加载校验
│  │  ├─ setup-security.ts             # Helmet, CORS, 限流等安全配置
│  │  ├─ setup-validation.ts           # 全局 Zod/Pipes 输入校验
│  │  ├─ setup-swagger.ts              # OpenAPI Swagger 配置
│  │  ├─ setup-logger.ts               # Pino logger 绑定
│  │  └─ setup-observability.ts        # OTel collector trace/metrics 激活
│  ├─ health/                          # 统一健康检查端口
│  │  ├─ health.controller.ts
│  │  └─ health.module.ts
│  └─ modules/                         # 本服务特有的轻量级应用逻辑（复杂逻辑沉淀到 libs/domains）
│     └─ user/
│        ├─ user.module.ts
│        ├─ user.controller.ts
│        ├─ user.service.ts
│        └─ user.repository.ts
├─ Dockerfile                          # 本服务的独立 Docker 构建配置文件
├─ project.json                        # Nx 项目配置文件 (定义 targets, tags)
└─ tsconfig.app.json                   # TypeScript 构建配置
```

---

## 二、main.ts 标准写法

服务引导必须解耦到各自的 `bootstrap` 模块中，保证 `main.ts` 的结构干净清晰：

```ts
import { NestFactory } from "@nestjs/core";
import { AppModule } from "./app.module";
import { setupSecurity } from "./bootstrap/setup-security";
import { setupValidation } from "./bootstrap/setup-validation";
import { setupSwagger } from "./bootstrap/setup-swagger";
import { setupLogger } from "./bootstrap/setup-logger";
import { setupObservability } from "./bootstrap/setup-observability";

async function bootstrap() {
  // 1. 初始化 OpenTelemetry，必须在最前加载
  setupObservability();

  const app = await NestFactory.create(AppModule, {
    bufferLogs: true, // 启用缓冲日志以防启动日志丢失
  });

  // 2. 依次加载基建
  setupLogger(app);
  setupSecurity(app);
  setupValidation(app);
  setupSwagger(app);

  const port = Number(process.env.PORT || 3000);

  // 3. 监听
  await app.listen(port, "0.0.0.0");
}

bootstrap();
```

---

## 三、全局响应格式 (Standard Response Format)

微服务对外输出的成功响应必须统一通过全局拦截器包装为如下 JSON 结构，不得直接返回原始对象：

```json
{
  "code": 0,
  "message": "success",
  "data": {},
  "requestId": "req_xxx",
  "timestamp": "2026-05-22T00:00:00.000Z"
}
```

- **code**：`0` 表示完全成功，非 `0` 表示业务级逻辑错误。
- **message**：人类可读的提示信息。
- **data**：具体的有效载荷（Payload）。
- **requestId**：当前请求的唯一追踪 ID（与 OTel 串联）。
- **timestamp**：ISO 时间戳。

---

## 四、全局错误格式 (Standard Error Format)

所有的异常必须被全局异常过滤器（Exception Filter）拦截，并格式化输出以下结构，禁止泄露未捕获的报错堆栈到外网：

```json
{
  "code": "USER_NOT_FOUND",
  "message": "User not found",
  "requestId": "req_xxx",
  "path": "/api/users/1",
  "timestamp": "2026-05-22T00:00:00.000Z"
}
```

- **code**：业务层约定的错误字符串编码（而非只提供 HTTP 状态码），方便客户端进行特定的逻辑匹配。
- **message**：具体的错误描述。
- **requestId**：运维排查问题的关键请求追踪 ID。
- **path**：触发错误的 HTTP 请求路径。
