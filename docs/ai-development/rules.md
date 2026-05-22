# AI 托管开发规范与约束

本 Monorepo 架构从一开始就对 AI（如 Cursor, Copilot, Cline, Antigravity 等）开发友好度进行了原生考量。为防止 AI 助手在不理解整体架构的前提下胡乱修改项目目录、跨越边界或退化代码质量，AI 必须严格执行本章约定的底层约束与开发步骤。

---

## 一、AI 开发必须遵守的核心原则 (Strict Rules)

1. **禁止手动创建应用与库目录**：新加项目必须调用 `pnpm nx g` 系列生成器命令，不得私自使用 `mkdir` 拷贝代码生成目录。
2. **禁止破坏前后端物理边界**：前端项目（`scope:frontend`）绝对禁止直接导入或引入后端项目（`scope:backend`）的任何代码或类型。
3. **禁止将业务引入底层库**：共享底层库（`scope:shared`）绝对不能依赖任何业务模块（`scope:domain`）或含有具体业务场景。
4. **禁止绕过契约声明接口**：前端请求必须基于 `openapi.json` 生成，禁止前端开发人员自行手写 API 请求类型定义。
5. **禁止在业务代码中直接读取 `process.env`**：后端读取环境变量必须通过 `libs/backend/config` 进行统一类型过滤，禁止直接使用裸环境变量。
6. **禁止明文输出敏感信息**：日志记录时必须过滤脱敏字段，禁止打印明文密码、密钥或用户身份/银行信息。
7. **禁止跳过测试**：所有修改必须附带更新对应的单元/集成/E2E测试，禁止直接去除 CI 测试阻断标识。
8. **禁止修改底层架构依赖树**：禁止在未经架构委员会评审的前提下擅自修改 `eslint.config.js` 的 `depConstraints` 边界规则。

---

## 二、AI 推荐规则文件划分

建议在 `docs/ai-development/` 目录下放置以下垂直领域的子规则，以便在编写 prompt 或开启 AI 工作流时，让 AI 能够按需加载：

- `project-overview.md`：项目架构与背景定位。
- `architecture-rules.md`：核心依赖层级与控制反转原则。
- `module-boundaries.md`：具体的 tags 分配列表。
- `coding-standards.md`：代码风格与 ESLint Flat Config 适配规则。
- `generate-service-guide.md`：新增微服务的流程指南。
- `generate-feature-guide.md`：新增前端 Feature 块的流程指南。
- `observability-rules.md`：指标埋点与日志脱敏规范。
- `forbidden-actions.md`：AI 禁止操作的高清黑名单。

---

## 三、AI 新增后端微服务的标准执行流程

AI 接收到“新增后端微服务”的任务时，必须**严格按照以下 10 步**顺序链执行：

```txt
1. 执行 Generator 生成命令: pnpm nx g @nx/nest:app [service-name]
   ↓
2. 在 project.json 中添加对应的 tags (scope, type, domain)
   ↓
3. 引入 backend-config 并编写本服务的环境变量 zod Schema
   ↓
4. 在入口 main.ts 中注册接入 backend-logger 统一日志
   ↓
5. 在 app.module 中引入并启用 backend-observability 监控能力
   ↓
6. 编写对应的 readiness 和 liveness 健康检查 HTTP 路由
   ↓
7. 在项目根目录下生成专用的 Dockerfile
   ↓
8. 在 infra/k8s/ 下添加本微服务的 deployment & service yaml 清单
   ↓
9. 在 .github/workflows/ 中添加受影响 CI 构建与自动化部署的目标 target 验证
   ↓
10. 在微服务目录下编写 README.md，明确接口规格及启动指南
```

---

## 四、AI 新增业务功能特征的标准执行流程

AI 接收到“实现一个业务功能（如用户注册，订单下单）”任务时，必须**严格按照以下 8 步**顺序链执行：

```txt
1. 先修改 contracts/api 或 contracts/events 契约，声明新的 DTO 或事件格式，并完成合并
   ↓
2. 再修改 libs/domains/[domain] 编写/修改核心实体业务逻辑、值对象、领域服务，并完成 100% 单测
   ↓
3. 在后端应用层（application/use-cases）和基础设施层（infrastructure/repositories）编写实现，编写集成测试
   ↓
4. 修改控制器层（interface/controllers）对外挂载 HTTP 路由，自动通过全局 Pipe 检验 DTO 输入
   ↓
5. 运行 API Client 脚本生成最新的前端 api-client API 请求 hooks
   ↓
6. 编写或修改前端页面/特征模块（frontend feature）的 components、hooks，配合刚生成的 hooks 渲染界面
   ↓
7. 添加前端页面 Playwright 交互 E2E 测试
   ↓
8. 补充接口与架构自述文档，向开发团队发起 PR 请求
```
