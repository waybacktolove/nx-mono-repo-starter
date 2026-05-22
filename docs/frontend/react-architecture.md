# React 前端生产架构

前端应用旨在保持界面逻辑与页面交互的流畅性。为了防止前端应用随着页面数量的增加而逐渐失控，我们规定了严格的 Feature 开发机制、统一请求客户端以及强类型的可观测捕获。

---

## 一、应用层目录结构

每个 React 独立应用（放在 `apps/` 下）均必须遵守以下标准目录结构：

```txt
apps/[frontend-app-name]/
├─ src/
│  ├─ app/                             # 全局配置中心
│  │  ├─ App.tsx                       # 渲染主入口
│  │  ├─ providers.tsx                 # 统一放置全局 Providers (Query, Theme, Router, Auth)
│  │  ├─ router.tsx                    # 路由定义表
│  │  └─ error-boundary.tsx            # 顶层异常兜底白屏捕获组件
│  │
│  ├─ pages/                           # 页面路由容器（只负责路由分发，不做具体业务逻辑）
│  │  ├─ dashboard/
│  │  ├─ users/
│  │  └─ login/
│  │
│  ├─ features/                        # 应用级功能组件模块，按高内聚封装
│  │  ├─ auth/
│  │  ├─ user-management/
│  │  └─ dashboard/
│  │
│  ├─ layouts/                         # 统一样式布局模板（如 MainLayout, AuthLayout）
│  ├─ assets/                          # 静态资源（图标、背景图等）
│  └─ main.tsx                         # DOM 挂载入口
```

---

## 二、Feature 设计结构

为了方便维护，建议在前端开发中把具体业务模块以 `feature` 为单位进行高度封装。每个 `feature` 的内部设计结构如下：

```txt
features/user-management/
├─ components/                         # 本 feature 专属组件（如 UserCard, UserListTable）
├─ hooks/                              # 本 feature 专属 React Hooks (如 useUserActions)
├─ api/                                # 请求方法封装（调用 libs/frontend/api-client 的服务）
├─ schemas/                            # 前端表单 Zod 校验规则与类型
├─ stores/                             # Zustand / 状态管理定义
├─ pages/                              # 功能级视图组件
└─ index.ts                            # 唯一对外的入口（其他模块必须只通过 index.ts 引用本 feature 的导出）
```

---

## 三、前端 HTTP 请求规范 (API Request Standards)

禁止在具体页面、组件中任意调用 `fetch` 或直接使用全局 `axios` 实例。必须统一调用基础设施共享库 `libs/frontend/api-client` 的配置：

### 1. 统一请求拦截与追踪透传

`apiClient` 会自动注入必要的运维追踪请求头：

```ts
apiClient.get("/users", {
  headers: {
    "x-request-id": requestId, // 运维串联链路日志唯一 ID
    traceparent, // OpenTelemetry 规范 trace 透传字段
  },
});
```

---

## 四、前端权限控制体系

前端权限控制划分为三个层级，配合后端的 RBAC/ABAC 进行双重拦截：

1. **路由权限 (Route Guards)**：在全局路由配置中，对不具备某角色的用户直接进行重定向或跳转 403 页面。
2. **菜单权限 (Navigation Menu)**：根据当前登录用户的权限列表，动态渲染或隐藏侧边导航菜单。
3. **按钮权限 (UI Elements Component)**：使用统一的权限组件包裹具体的交互控件：

```tsx
import { Permission } from "@enterprise-nx/frontend-auth";

function UserControlPanel() {
  return (
    <div>
      {/* 只有具备 user:create 权限的用户才会看到并能点击新增按钮 */}
      <Permission permission="user:create">
        <Button>新增用户</Button>
      </Permission>
    </div>
  );
}
```

---

## 五、前端可观测性捕获

前端属于用户交互的第一现场，必须全面收集以下监控数据，并上报至 Sentry 与 OTel 收集器：

- **页面 JS 异常**：捕获 React Error Boundary 触发的全局未捕获 Crash 错误。
- **接口报错**：捕获所有 API 请求返回的非 200 异常及状态码。
- **性能指标**：收集 Core Web Vitals (包括 LCP、INP、CLS、FCP)。
- **路由切换耗时**：统计用户切换路由的等待响应时间。
- **前后端 Trace 串联**：通过在 HTTP Header 中透传 OTel Trace 信息，保证前端的动作能与后端微服务、数据库的日志在 Tempo 中形成完整的链路图。
