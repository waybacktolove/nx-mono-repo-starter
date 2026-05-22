# 模块边界与依赖治理

在 Monorepo 项目中，依赖管理的松散极易导致 “前端模块依赖后端实现”、“工具类库反向依赖业务逻辑” 等混乱依赖。本项目通过 Nx tags 以及 ESLint 的 `@nx/enforce-module-boundaries` 规则进行严格的工程硬约束。

---

## 一、推荐 Tag 设计

每个项目（不管是前端应用、后端应用还是共享库）都必须在其配置文件（如 `project.json`）中显式定义 `tags`。我们从三个维度对项目打标：

```json
{
  "tags": ["scope:backend", "type:app", "domain:user"]
}
```

### 1. Scope 维度（边界作用域）

- `scope:frontend`：前端专属项目（如前端应用、组件库等）。
- `scope:backend`：后端专属项目（如微服务、NestJS 基础库等）。
- `scope:domain`：业务领域实现库。
- `scope:contracts`：跨端/跨服务接口契约定义。
- `scope:shared`：纯公共底层能力。
- `scope:infra`：基础设施部署与配置。

### 2. Type 维度（项目类型）

- `type:app`：可部署的最终运行应用（如 web-admin 或 user-service）。
- `type:feature`：大块前端功能页面或后端控制器层。
- `type:ui`：纯视觉 UI 组件（如按钮、表格组件，不应带有业务逻辑）。
- `type:data-access`：数据请求封装、API 客户端及数据库 Repository。
- `type:util`：纯工具类或算法封装。
- `type:contract`：接口 DTO、Protobuf 或 MQ 契约定义。
- `type:domain`：领域模型与业务规则逻辑。

### 3. Domain 维度（业务域隔离）

- `domain:user`：用户相关的业务领域。
- `domain:order`：订单相关的业务领域。
- `domain:payment`：支付相关的业务领域。
- `domain:auth`：认证相关的业务领域。
- `domain:shared`：跨领域或与业务领域解耦的公共域。

---

## 二、依赖方向规则

我们的架构只允许**自上而下**单向依赖，严格禁止循环依赖和逆向依赖：

```txt
apps (应用入口层)
  ↓
features / domains (功能与业务逻辑层)
  ↓
contracts (契约接口层)
  ↓
shared / infrastructure (底层公共与基础设施层)
```

### 1. 绝对禁止的行为 (Forbidden Dependencies)

- **禁止反向依赖**：`shared` 绝对不能依赖任何业务相关的 `domains`。
- **禁止跨端穿透**：前端项目（`scope:frontend`）绝对禁止直接导入后端项目（`scope:backend`）的代码。
- **禁止直接共享控制器**：后端微服务 `apps` 之间禁止相互依赖或调用。
- **禁止契约依赖业务**：`contracts` 只能依赖 `shared`，不能依赖任何具体的后端逻辑。
- **禁止跨域强耦合**：`domain:user` 绝对不能直接依赖 `domain:payment`。不同业务域之间若有交互，必须通过 `contracts` 定义的事件或 HTTP 客户端在应用层组装，或者通过事件驱动解耦。

---

## 三、ESLint 边界规则配置

在根目录的 `eslint.config.js` 中配置以下规则，该配置会在 CI 流程中通过 `nx affected -t lint` 强制运行。一旦发现有越界依赖，直接抛错阻断构建。

```js
// eslint.config.js
module.exports = [
  // 其他 ESLint 平铺配置 (Flat Config)
  {
    files: ["*.ts", "*.tsx", "*.js", "*.jsx"],
    rules: {
      "@nx/enforce-module-boundaries": [
        "error",
        {
          enforceBuildableLibDependency: true,
          allow: [],
          depConstraints: [
            {
              // 前端 scope 限制：只允许依赖前端库、契约库和纯共享底层库
              sourceTag: "scope:frontend",
              onlyDependOnLibsWithTags: ["scope:frontend", "scope:shared", "scope:contracts"],
            },
            {
              // 后端 scope 限制：只允许依赖后端库、契约库、领域库和纯共享底层库
              sourceTag: "scope:backend",
              onlyDependOnLibsWithTags: ["scope:backend", "scope:shared", "scope:contracts", "scope:domain"],
            },
            {
              // 领域逻辑限制：只允许依赖其他领域库（需遵循域隔离）、契约库和共享底层库
              sourceTag: "scope:domain",
              onlyDependOnLibsWithTags: ["scope:domain", "scope:shared", "scope:contracts"],
            },
            {
              // 接口契约限制：只允许依赖纯共享底层库或自身的契约定义
              sourceTag: "scope:contracts",
              onlyDependOnLibsWithTags: ["scope:shared", "scope:contracts"],
            },
            {
              // 共享底层限制：只能自嗨，绝对禁止依赖任何上层或业务库
              sourceTag: "scope:shared",
              onlyDependOnLibsWithTags: ["scope:shared"],
            },
          ],
        },
      ],
    },
  },
];
```
