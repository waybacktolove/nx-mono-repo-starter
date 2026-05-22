# CI/CD、Docker与K8s部署规范

为了维持高交付效率，我们要求将 CI 校验时间缩至最短，并确保容器化制品在物理环境中的部署达到生产级安全可靠标准。

---

## 一、CI/CD 生产流水线

在 Monorepo 工作区中，每次推送分支或发起 PR，流水线绝不进行“全量重构编译”。我们利用 `nx affected` 根据代码提交差异，精准圈定并仅运行受影响的应用和库任务：

### 1. Pull Request 阶段 (PR 合并前验证)

PR 流水线以防御代码退化为主要目的，运行以下步骤：

```bash
# 安装依赖
pnpm install --frozen-lockfile
# 校验整个仓库的代码格式规范
pnpm nx format:check
# 对本次提交受影响的项目进行代码检查
pnpm nx affected -t lint --base=origin/main --head=HEAD
# 对本次提交受影响的项目进行静态类型检查
pnpm nx affected -t typecheck --base=origin/main --head=HEAD
# 对本次提交受影响的项目执行单元测试
pnpm nx affected -t test --base=origin/main --head=HEAD
# 对受影响的应用进行试构建编译，防止构建报错
pnpm nx affected -t build --base=origin/main --head=HEAD
```

### 2. Main 分支阶段 (合并主分支后部署)

一旦 PR 获批合入 `main` 主分支，CI 自动开启发布构建流水线：

1. **Affected 增量构建**：利用 `nx affected -t build` 生成可发布的 dist 制品。
2. **Docker 镜像打包**：在受影响项目下编译对应的生产 Docker 镜像。
3. **镜像推送 (Push)**：打上版本 Tag 与 Git Commit Hash，推送至企业私有 Harbor / AWS ECR 仓库。
4. **Staging 灰度部署**：自动更新 Staging 预发布环境的 Kubernetes 部署清单。
5. **自动化冒烟测试**：对预发布环境执行一轮 E2E 自动化接口冒烟校验。
6. **人工审批**：安全/研发负责人审批通过后，开启滚动更新生产环境（Production Environment）。

---

## 二、Docker 生产规范

每个部署应用均需在自己项目根目录下存放独立的 `Dockerfile`。推荐使用**多阶段构建（Multi-stage Build）**以最小化生产镜像体积，同时保障开发依赖不带入生产镜像：

### NestJS 标准微服务 Dockerfile 示例

```dockerfile
# --- 阶段一：安装开发依赖并缓存 ---
FROM node:22-alpine AS deps
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN corepack enable && pnpm install --frozen-lockfile

# --- 阶段二：使用脚手架增量构建 ---
FROM node:22-alpine AS builder
WORKDIR /app
COPY . .
COPY --from=deps /app/node_modules ./node_modules
RUN corepack enable && pnpm nx build user-service

# --- 阶段三：生产运行环境只保存 dist 和运行依赖 ---
FROM node:22-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production

# 复制编译后的代码
COPY --from=builder /app/dist/apps/user-service ./
# 复制生产环境所需的依赖库以防体积过大
COPY --from=builder /app/node_modules ./node_modules

# 避免使用 root 用户运行容器
USER node

EXPOSE 3000
CMD ["node", "main.js"]
```

---

## 三、Kubernetes 部署规范

所有后端服务部署至 Kubernetes 集群时，其配置清单（Yaml 或 Helm Chart）必须满足以下安全与自愈（Self-healing）指标：

### 1. 探针配置 (Liveness & Readiness Probes)

必须配置 HTTP 探针，严禁直接使用 TCP 端口探测，防止服务“假死”（接口已不响应，但 TCP 连接仍能建立）：

```yaml
readinessProbe:
  httpGet:
    path: /health/ready
    port: 3000
  initialDelaySeconds: 15
  periodSeconds: 10

livenessProbe:
  httpGet:
    path: /health/live
    port: 3000
  initialDelaySeconds: 30
  periodSeconds: 20
```

### 2. 容器资源限制 (Resource Limits)

为了防范某个服务的内存泄露或 CPU 飙升导致整台物理宿主机挂掉，各 Deployment 必须严格限定资源 requests 与 limits，且根据“延迟敏感度”设置合理的配比：

```yaml
resources:
  requests:
    cpu: 100m
    memory: 256Mi
  limits:
    cpu: 1000m
    memory: 1024Mi
```

- **requests**：容器启动时集群调度预留的最小保底资源。
- **limits**：容器能消耗的最高物理资源。一旦内存超过 limits，Kubernetes 会立即向容器发送 OOMKilled 信号并重启该 Pod。
