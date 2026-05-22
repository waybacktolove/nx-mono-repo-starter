# DDD 领域层架构设计

为了保证复杂核心业务的稳定性，建议将核心业务领域（如 `user`, `order`, `payment` 等）封装成独立的库（放在 `libs/domains/`），并使用轻量级的领域驱动设计（DDD）进行分层隔离。

---

## 一、轻量 DDD 目录结构

每个业务领域项目必须遵守以下四层结构：

```txt
libs/domains/[domain-name]/
├─ src/
│  ├─ domain/                          # 1. 领域核心层（绝对纯净，没有任何外部框架依赖）
│  │  ├─ entities/                     # 领域实体 (如 User, Order 等)
│  │  ├─ value-objects/                # 值对象 (如 Email, Money 等)
│  │  ├─ services/                     # 领域服务 (处理跨实体的复杂业务规则)
│  │  └─ events/                       # 领域事件定义
│  │
│  ├─ application/                     # 2. 应用服务层（用例流程编排，不包含框架细节）
│  │  ├─ use-cases/                    # 具体业务用例流 (如 CreateOrderUseCase)
│  │  ├─ commands/                     # 命令 (CQRS Command)
│  │  ├─ queries/                      # 查询 (CQRS Query)
│  │  └─ repositories/                 # 领域层定义的 Repository 接口（注意：仅定义接口，无实现）
│  │
│  ├─ infrastructure/                  # 3. 基础设施层（数据库读写、外部服务调用、第三方库集成）
│  │  ├─ repositories/                 # Application 中定义 Repository 接口的具体实现 (如 PrismaRepository)
│  │  └─ mappers/                      # 数据实体 (DB Entity) 与领域实体 (Domain Entity) 相互转换的映射器
│  │
│  ├─ interface/                       # 4. 用户接口层（对外路由与输入输出适配）
│  │  ├─ controllers/                  # NestJS 控制器 (REST API Controllers)
│  │  ├─ resolvers/                    # GraphQL Resolvers (若有)
│  │  └─ dto/                          # 输入数据传输对象校验
│  │
│  └─ index.ts                         # 暴露对外的接口定义
```

---

## 二、推荐依赖方向

DDD 的分层依赖方向必须遵循**内层决定外层，外层依赖内层**的原则，禁止任何逆向穿透：

```txt
interface (最外层：Controller / DTO)
   ↓
application (编排层：UseCase / Repository Interface)
   ↓
domain (最核心：Entity / ValueObject)
```

- **基础设施的控制反转 (IOC)**：基础设施层（`infrastructure`）实现应用层（`application`）中定义的 Repository 接口，从而使业务核心不依赖特定的数据库框架或外部驱动。

---

## 三、核心原则：保持领域的绝对纯净 (Domain Purity)

领域层（`src/domain/`）是整个软件系统的心脏，必须是**纯净的 TypeScript 实现**，绝对禁止引入任何技术框架代码：

1. **零框架依赖**：`domain/` 中**不能出现**任何 `@nestjs/common`、`@nestjs/typeorm`、`@prisma/client` 等框架或数据库相关的装饰器和类。
2. **零外部交互**：领域实体和领域服务不能直接发起 HTTP 请求、不能直接读取 Redis 缓存、不能直接调用物理数据库。
3. **只表达规则**：`domain/` 的代码应该只用来校验业务边界、修改实体内部状态以及在状态变化时抛出“领域事件”。

通过这种方式，日后如果更换数据库、升级 NestJS 版本甚至转换后端框架，核心业务规则的代码将不受任何影响，这也使得核心业务能够极其轻松地进行 100% 覆盖率的单元测试。
