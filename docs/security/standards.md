# 安全生产与权限设计规范

为了保证整个微服务系统的高可靠性与合规性，在开发前后端交互逻辑时，必须严格执行安全生产防护规范。

---

## 一、后端基础安全防线 (Backend Security Shield)

后端服务在接收请求时，必须由安全基建库 `libs/backend/security` 进行如下统一控制配置：

1. **Helmet 头部防护**：自动设置诸如 `X-Frame-Options`、`X-Content-Type-Options`、`Content-Security-Policy` 等 HTTP 安全标头，防御基本的跨站及注入攻击。
2. **CORS 严格白名单**：生产环境绝对禁止使用 `cors: { origin: '*' }`，必须通过配置项读取经安全团队批准的真实前端域名白名单。
3. **Rate Limit 访问限流**：暴露于外网的接口必须针对 IP 进行访问速率限制（如非登录接口 1 分钟内限制 100 次），防范暴力破解或恶意爬虫。
4. **JWT 过期控制与双 Token 机制**：
   - 采用双 Token 轮换设计（Access Token + Refresh Token）。
   - Access Token 有效期较短（如 15 分钟），Refresh Token 有效期较长（如 7 天）并存储于 HttpOnly、Secure 的 Cookie 中。
   - 开启 Refresh Token 自动轮换（Rotation）检测，防止 Token 窃取重复使用。
5. **密码加密处理**：用户密码入库时必须采用 `argon2` 或 `bcrypt` 加盐哈希，严禁明文或使用不安全散列（MD5, SHA1）。
6. **防范 SQL 注入与 XSS**：
   - 持久层必须强制使用 Prisma / TypeORM 的参数化查询，杜绝拼接 SQL。
   - 接收用户输入的富文本必须通过 HTML 消毒库（如 `DOMPurify` 或 `sanitize-html`）进行 XSS 净化。
7. **文件上传安全**：
   - 上传端点必须限制允许的文件后缀名（禁止上传 `.exe`, `.js`, `.sh`, `.php` 等可执行文件）。
   - 设置硬性的文件大小上限（Size Limit），防范服务器磁盘耗尽引发拒绝服务攻击。

---

## 二、统一权限管理体系

我们支持基于角色（RBAC）和基于属性（ABAC）的细粒度权限校验系统。

### 1. 权限数据模型 (Permissions Model)

```txt
User (用户)
  ↓
Role (角色)
  ↓
Permission (权限标签)
  ↓
Resource + Action (资源项 + 操作行为)
```

### 2. 标准权限编码定义

权限标签统一使用 `resource:action` 格式命名，保持语义一致：

- `user:create`：新增用户
- `user:read`：查询用户信息
- `user:update`：更新用户信息
- `user:delete`：注销删除用户
- `order:approve`：审批订单
- `order:refund`：触发退款

### 3. 操作审计 (Audit Log)

- 所有高危权限交互（如删除、资金更改、角色变更）必须自动通过 `libs/backend/audit-log` 拦截并生成无法篡改的物理审计日志，备查安全审计。

---

## 三、原生多租户隔离设计 (Multi-Tenancy)

如果是 SaaS 应用或复杂的集团级应用，必须自底向上内置多租户隔离规范：

1. **唯一租户标识**：所有的核心业务表在数据库 Schema 中必须强制包含 `tenant_id` 字段（数据类型为 UUIDv7 或 String）。
2. **逻辑隔离控制**：
   - 后端拦截器或上下文管理器必须在每次收到 HTTP 请求时解析用户的 `tenantId`（通常包含在 JWT 中）。
   - 数据库持久层（如 Prisma / TypeORM 拦截插件）必须自动在所有的查询及写操作 SQL 中隐式注入 `AND tenant_id = current_tenant_id` 条件。
   - **绝对严禁**由业务层开发者手工在每个 Service 查询中硬写租户条件，从技术底层杜绝因遗漏条件导致的跨租户数据越权读取事故。
