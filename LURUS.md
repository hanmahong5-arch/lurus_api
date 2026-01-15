# Lurus API - Enterprise LLM Gateway

> Lurus 企业级 LLM 统一接口网关，基于 [QuantumNous/new-api](https://github.com/QuantumNous/new-api) 定制开发。

## 项目定位

本项目是 Lurus 公司的核心基础设施服务，提供：

- **统一 LLM 接口**: 支持 40+ AI 模型提供商的统一接口
- **企业级账户管理**: 用户、团队、配额管理
- **计费与统计**: 使用量统计、成本分析
- **高可用部署**: K8s 原生支持，ArgoCD GitOps 管理

## 架构位置

```
                    ┌─────────────────────────────────────┐
                    │         api.lurus.cn (8850)         │
                    │           Lurus API                 │
                    │       LLM Unified Gateway           │
                    └─────────────────────────────────────┘
                                    │
                    ┌───────────────┴───────────────┐
                    │                               │
            ┌───────▼───────┐               ┌──────▼──────┐
            │  AI Providers │               │   Lurus     │
            │  Claude/GPT/  │               │  Services   │
            │  Gemini/...   │               │  (8851+)    │
            └───────────────┘               └─────────────┘
```

## 开发流程

### 本地开发

```bash
# 1. 克隆仓库
git clone https://github.com/hanmahong5-arch/lurus-api.git
cd lurus-api

# 2. 安装前端依赖
cd web && bun install && cd ..

# 3. 运行开发服务器
# 前端热重载
cd web && bun run dev

# 后端
go run main.go
```

### 同步上游更新

```bash
# 添加上游仓库
git remote add upstream https://github.com/QuantumNous/new-api.git

# 获取上游更新
git fetch upstream

# 合并上游 main 分支
git merge upstream/main

# 解决冲突后推送
git push origin main
```

### 构建镜像

```bash
# 本地构建
docker build -t lurus-api:dev .

# 推送到 GHCR (CI/CD 自动执行)
docker push ghcr.io/hanmahong5-arch/lurus-api:latest
```

## 部署

### K8s 部署 (GitOps)

项目通过 ArgoCD 自动部署：

1. 推送代码到 `main` 分支
2. GitHub Actions 构建并推送镜像
3. ArgoCD 检测新镜像并自动部署

手动部署：

```bash
# 应用 K8s 配置
kubectl apply -k deploy/k8s/

# 创建 Secrets (首次)
kubectl create secret generic lurus-api-secrets \
  --from-literal=SQL_DSN="postgres://lurus:PASSWORD@lurus-pg-rw.database.svc.cluster.local:5432/newapi?sslmode=disable" \
  -n lurus-system
```

### 环境变量

| 变量 | 说明 | 默认值 |
|------|------|--------|
| `PORT` | 服务端口 | 3000 |
| `SQL_DSN` | PostgreSQL 连接字符串 | - |
| `REDIS_CONN_STRING` | Redis 连接字符串 | - |
| `TZ` | 时区 | Asia/Shanghai |

## 定制开发

### 企业特性规划

- [ ] 集成 Lurus 统一认证 (Casdoor)
- [ ] 接入 NATS 事件总线
- [ ] 自定义计费逻辑
- [ ] 多租户隔离
- [ ] 审计日志增强

### 分支策略

- `main`: 生产分支，与 K8s 部署同步
- `develop`: 开发分支
- `feature/*`: 功能开发
- `upstream-sync`: 上游同步

## 相关链接

- [上游项目](https://github.com/QuantumNous/new-api)
- [API 文档](https://docs.newapi.pro)
- [Lurus 集群文档](../重要信息.md)

## 端口规范

本服务遵循 Lurus 端口规范：

| 端口 | 服务 |
|------|------|
| 8850 | Lurus API (本服务) |
| 8851 | Gateway Service |
| 8852 | Billing Service |
| ... | ... |

详见 `重要信息.md` 端口规范章节。
