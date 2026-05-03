# 产品需求文档：后端架构与服务

**文档状态**：V2.1 FINAL — 已同步总PRD V5.0  
**来源**：从《PRD_主文档_AI驱动的双角色低代码开发生态系统.md》V2.2 提取整合  
**关联文档**：《PRD_子文档_可视化画布核心.md》《PRD_子文档_AI粘合引擎.md》《PRD_子文档_组件系统与市场.md》《PRD_子文档_项目导出引擎.md》

---

## 目录

1. 概述
2. 系统架构
3. 数据库设计
4. API 端点全集
5. 认证与授权
6. AI 服务集成
7. 组件存储与 CDN
8. 应用发布与部署
9. Webhook 与数据持久化
10. 安全基线
11. 离线与容错
12. MVP 范围

---

## 1. 概述

后端为低代码平台提供数据持久化、用户认证、AI 代理、组件存储、应用发布等核心服务。

### 1.1 技术选型

| 组件 | 方案 | 选型理由 |
|------|------|---------|
| 运行时 | Node.js + Express / Fastify | TypeScript 全栈，前后端统一语言 |
| 数据库 | PostgreSQL 15+ | JSONB 支持灵活存储 AppDefinition，全文搜索 tsvector |
| 缓存 | Redis | AI Prompt 缓存 (TTL 24h)、会话存储 |
| 认证 | JWT (Access 15min + Refresh 7d) | 无状态，适合 API 网关 |
| 文件存储 | 本地 FS (MVP) / S3 (V1.1) | 组件产物 + 预览图 |
| CDN | CloudFront / Cloudflare (V1.1) | 组件 ESM bundle 分发 |
| 消息队列 | BullMQ / RabbitMQ (V1.1) | 异步通知、构建任务 |
| 支付 | Stripe Connect (V1.1) | 多租户分账 |
| 全文搜索 | PostgreSQL tsvector (MVP) / Elasticsearch (V1.1) | 组件搜索 |

### 1.2 架构图

```
┌─────────────────────────────────────────────────────┐
│                    前端 (React SPA)                   │
│                  localhost:5173                       │
└──────────────┬──────────────────────────────────────┘
               │ HTTP/REST
               ▼
┌─────────────────────────────────────────────────────┐
│                 API Gateway (Express/Fastify)         │
│  ┌─────────┬─────────┬─────────┬──────────────────┐ │
│  │ Auth    │ Rate    │ CORS    │ Request Size     │ │
│  │ JWT     │ Limiter │ Whitelist│ Limit (10MB)    │ │
│  └─────────┴─────────┴─────────┴──────────────────┘ │
├─────────────────────────────────────────────────────┤
│                    服务层                              │
│  ┌──────────┬──────────┬──────────┬──────────────┐  │
│  │ 用户服务  │ 应用服务  │ 组件服务  │ AI 代理服务   │  │
│  │ (CRUD)   │ (CRUD)   │ (CRUD)   │ (Claude/GPT) │  │
│  ├──────────┼──────────┼──────────┼──────────────┤  │
│  │ 构建服务  │ Webhook  │ 通知服务  │ 文件存储     │  │
│  │ (导出ZIP) │ (转发)   │ (邮件/站内)│ (CDN/S3)   │  │
│  └──────────┴──────────┴──────────┴──────────────┘  │
├─────────────────────────────────────────────────────┤
│                    数据层                              │
│  ┌──────────┬──────────┬──────────┬──────────────┐  │
│  │PostgreSQL│  Redis   │   S3     │ Elasticsearch│  │
│  │ (主存储) │ (缓存)   │ (文件)   │ (搜索, V1.1) │  │
│  └──────────┴──────────┴──────────┴──────────────┘  │
└─────────────────────────────────────────────────────┘
```

---

## 2. 数据库设计

### 2.1 ER 概要

```
users ──< apps ──< app_submissions
  │         │
  │         ├──< component_installs >── components
  │         └──< publish_snapshots
  │         └──< draft_snapshots
  │
  ├──< prompt_feedback
  ├──< ai_usage
  ├──< notifications
  └──< password_reset_tokens
```

### 2.2 表结构

```sql
-- ========== 用户表 ==========
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  name VARCHAR(100) NOT NULL,
  password_hash VARCHAR(255) NOT NULL,  -- bcrypt
  avatar_url TEXT,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- ========== 应用表 ==========
CREATE TABLE apps (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  name VARCHAR(200) NOT NULL DEFAULT '未命名应用',
  app_definition_jsonb JSONB NOT NULL DEFAULT '{}',  -- AppDefinition (pages + nodes + connections)
  status VARCHAR(20) NOT NULL DEFAULT 'draft',       -- draft / published / offline / archived
  published_at TIMESTAMPTZ,
  published_url TEXT,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX idx_apps_user_id ON apps(user_id);
CREATE INDEX idx_apps_status ON apps(status);

-- ========== 组件表（注册表） ==========
CREATE TABLE components (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  component_id VARCHAR(100) UNIQUE NOT NULL,     -- builtin-button, cmp-xxx
  display_name VARCHAR(200) NOT NULL,
  metadata_json JSONB NOT NULL,                   -- metadata.json 完整内容
  version VARCHAR(20) NOT NULL,                   -- SemVer
  author_id UUID REFERENCES users(id),
  trust_level VARCHAR(5) NOT NULL DEFAULT 'T0',  -- T0/T1/T2/T3
  safety_status VARCHAR(20) NOT NULL DEFAULT 'safe', -- safe / dangerous
  price_cents INT DEFAULT 0,
  cdn_url TEXT,                                   -- ESM bundle CDN 地址
  preview_url TEXT,                               -- 预览图 CDN 地址
  download_count INT DEFAULT 0,
  avg_rating DECIMAL(2,1),
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX idx_components_component_id ON components(component_id);
CREATE INDEX idx_components_trust_level ON components(trust_level);

-- ========== 组件安装记录（引用计数） ==========
CREATE TABLE component_installs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  component_id UUID NOT NULL REFERENCES components(id),
  app_id UUID NOT NULL REFERENCES apps(id) ON DELETE CASCADE,
  installed_version VARCHAR(20) NOT NULL,
  installed_at TIMESTAMPTZ DEFAULT now(),
  uninstalled_at TIMESTAMPTZ
);
CREATE INDEX idx_component_installs_component ON component_installs(component_id);
CREATE INDEX idx_component_installs_app ON component_installs(app_id);
-- 引用计数查询: SELECT COUNT(*) FROM component_installs WHERE component_id = $1 AND uninstalled_at IS NULL

-- ========== 应用提交数据 ==========
CREATE TABLE app_submissions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  app_id UUID NOT NULL REFERENCES apps(id) ON DELETE CASCADE,
  data_jsonb JSONB NOT NULL,
  webhook_status VARCHAR(20) DEFAULT 'pending',   -- pending / success / failed
  webhook_attempts INT DEFAULT 0,
  submitted_at TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX idx_app_submissions_app ON app_submissions(app_id);
-- 自动清理：90 天后 DELETE

-- ========== AI Prompt 反馈 ==========
CREATE TABLE prompt_feedback (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  app_id UUID REFERENCES apps(id),
  user_input TEXT NOT NULL,
  ai_output JSONB,
  canvas_context JSONB,
  action VARCHAR(20) NOT NULL,                     -- confirmed / rejected / modified
  modified_input TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX idx_prompt_feedback_action ON prompt_feedback(action);
CREATE INDEX idx_prompt_feedback_created ON prompt_feedback(created_at);

-- ========== AI 用量配额追踪（V3.3 商业化） ==========
-- 角色差异化配额：
--   Builder: 每日 10 次（AI 连接生成 + 静态校验）
--   Developer: 每日 25 次（含 IDE 中的代码分析 + 元数据生成 + 连接生成 + 静态校验）
--   Admin: 每日 50 次
-- （MVP 简化：所有角色统一 10 次/日，差异化配额在 V1.1 商业版启用）
CREATE TABLE ai_usage (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  role VARCHAR(20) NOT NULL DEFAULT 'builder',          -- builder / developer / admin
  date DATE NOT NULL DEFAULT CURRENT_DATE,            -- 按日统计
  usage_count INT NOT NULL DEFAULT 1,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now(),
  UNIQUE(user_id, date)                                -- 每日每用户一条记录
);
CREATE INDEX idx_ai_usage_user ON ai_usage(user_id);
CREATE INDEX idx_ai_usage_date ON ai_usage(date);
-- 免费额度：
--   Builder: 每日 10 次/用户。超出返回 429 + { upgrade: true }
--   Developer: 每日 25 次/用户
-- 查询：SELECT COALESCE(SUM(usage_count), 0) FROM ai_usage WHERE user_id = $1 AND date = CURRENT_DATE
CREATE TABLE publish_snapshots (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  app_id UUID NOT NULL REFERENCES apps(id) ON DELETE CASCADE,
  version INT NOT NULL,
  app_definition_jsonb JSONB NOT NULL,
  dependencies_jsonb JSONB NOT NULL,
  published_by UUID REFERENCES users(id),
  note TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX idx_snapshots_app ON publish_snapshots(app_id);
-- 每个应用最多 50 个快照（发布快照）

-- ========== 草稿快照（自动保存历史） ==========
CREATE TABLE draft_snapshots (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  app_id UUID NOT NULL REFERENCES apps(id) ON DELETE CASCADE,
  app_definition_jsonb JSONB NOT NULL,
  note TEXT,                                               -- 手动快照备注（自动快照为 NULL）
  created_at TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX idx_draft_snapshots_app ON draft_snapshots(app_id);
-- 每个应用最多 20 个草稿快照

-- ========== 通知表 ==========
CREATE TABLE notifications (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  type VARCHAR(20) NOT NULL CHECK (type IN ('urgent', 'warning', 'info', 'success')),
  title VARCHAR(200) NOT NULL,
  body TEXT,
  action_url TEXT,
  is_read BOOLEAN DEFAULT false,
  created_at TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX idx_notifications_user ON notifications(user_id);
CREATE INDEX idx_notifications_unread ON notifications(user_id) WHERE NOT is_read;
-- 通知保留 90 天，已读保留 30 天（由定时任务清理）

-- ========== 密码重置 Token 表 ==========
CREATE TABLE password_reset_tokens (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  token_hash VARCHAR(64) NOT NULL UNIQUE,    -- SHA-256(token)
  expires_at TIMESTAMPTZ NOT NULL,            -- 有效期 1 小时
  used_at TIMESTAMPTZ,                        -- 使用后标记
  created_at TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX idx_password_reset_user ON password_reset_tokens(user_id);
CREATE INDEX idx_password_reset_token ON password_reset_tokens(token_hash);
-- 过期 Token 由定时任务每日清理

-- ========== 全文搜索索引（组件） ==========
ALTER TABLE components ADD COLUMN search_vector tsvector;
CREATE INDEX idx_components_search ON components USING GIN(search_vector);

CREATE OR REPLACE FUNCTION update_component_search() RETURNS trigger AS $$
BEGIN
  NEW.search_vector :=
    setweight(to_tsvector('simple', COALESCE(NEW.display_name, '')), 'A') ||
    setweight(to_tsvector('simple', COALESCE(NEW.metadata_json->>'description', '')), 'B') ||
    setweight(to_tsvector('simple', COALESCE(NEW.metadata_json->>'tags', '')), 'C');
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_component_search BEFORE INSERT OR UPDATE ON components
  FOR EACH ROW EXECUTE FUNCTION update_component_search();
```

---

## 3. API 设计规范

### 3.0.1 统一响应格式

**成功响应**：
```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "page": 1,
    "pageSize": 20,
    "total": 156,
    "totalPages": 8
  }
}
```

- `data`：业务数据（单对象、数组或 null）
- `meta`：仅分页列表接口返回（含 page/pageSize/total/totalPages）
- 创建资源成功返回 HTTP 201，删除成功返回 HTTP 204（无响应体）

**错误响应**：
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "输入参数不合法",
    "details": [
      { "field": "email", "message": "邮箱格式不正确" }
    ],
    "requestId": "req_abc123"
  }
}
```

- `error.code`：机器可读的错误码（见 §3.0.2）
- `error.message`：人类可读的中文错误描述
- `error.details`：可选，字段级错误详��
- `error.requestId`：请求追踪 ID（用于日志排查）

### 3.0.2 标准错误码

| HTTP 状态码 | 错误码 | 说明 |
|------------|--------|------|
| 400 | `VALIDATION_ERROR` | 输入参数校验失败 |
| 400 | `INVALID_STATE_TRANSITION` | 非法的状态转换 |
| 401 | `UNAUTHORIZED` | 未提供有效认证凭据 |
| 401 | `TOKEN_EXPIRED` | Access Token 已过期 |
| 403 | `FORBIDDEN` | 无权限执行该操作 |
| 403 | `AI_QUOTA_EXCEEDED` | AI 调用配额已用完 |
| 404 | `NOT_FOUND` | 资源不存在 |
| 409 | `CONFLICT` | 资源冲突（如重复创建） |
| 413 | `FILE_TOO_LARGE` | 上传文件超出大小限制 |
| 422 | `UNPROCESSABLE` | 业务逻辑校验失败 |
| 429 | `RATE_LIMITED` | 请求频率超限 |
| 429 | `SUBMISSION_LIMIT_REACHED` | 免费版提交记录上限 |
| 429 | `EXPORT_COOLDOWN` | 导出间隔限制（1 小时） |
| 500 | `INTERNAL_ERROR` | 服务器内部错误 |
| 502 | `AI_SERVICE_UNAVAILABLE` | AI API 不可用 |
| 503 | `SERVICE_UNAVAILABLE` | 服务暂时不可用 |

### 3.0.3 分页规范

所有列表接口统一使用以下查询参数：

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `page` | number | 1 | 页码（从 1 开始） |
| `pageSize` | number | 20 | 每页数量（最大 100） |
| `sortBy` | string | 接口定义 | 排序字段 |
| `sortOrder` | enum | desc | asc / desc |
| `search` | string | — | 全文搜索关键词 |

响应中 `meta` 字段返回分页信息：
```json
{
  "meta": {
    "page": 1,
    "pageSize": 20,
    "total": 156,
    "totalPages": 8
  }
}
```

### 3.0.4 API 版本策略

- MVP/V1.1：无显式版本号（URL 路径不含版本前缀）
- V2.0+：URL 前缀版本 `/api/v2/...`
- 向后兼容原则：新增字段不断不破坏现有客户端，废弃字段至少保留 2 个大版本

### 3.0.5 请求日志与追踪

每个请求自动注入：
- `X-Request-ID`：UUID v7（时间排序），前端生成后传入，后端未收到时自动生成
- `X-Response-Time`：响应头返回处理耗时（毫秒）
- 所有后端日志包含 `requestId` 字段用于全链路追踪

---

## 3.1 API 端点全集（原 §3）

### 3.1 认证 `/api/auth`

| 端点 | 方法 | 说明 | MVP |
|------|------|------|-----|
| `/api/auth/register` | POST | 邮箱注册 `{ email, password, name }` → `{ user, tokens }` | ✅ |
| `/api/auth/login` | POST | 邮箱登录 `{ email, password }` → `{ user, accessToken, refreshToken }` | ✅ |
| `/api/auth/refresh` | POST | 刷新 Token `{ refreshToken }` → `{ accessToken }` | ✅ |
| `/api/auth/forgot-password` | POST | 发送密码重置邮件 `{ email }` | ✅ |
| `/api/auth/reset-password` | POST | 重置密码 `{ token, newPassword }` | ✅ |
| `/api/auth/me` | GET | 当前用户信息 | ✅ |
| `/api/auth/logout` | POST | 登出（作废当前 Refresh Token） | ✅ |
| `/api/auth/delete-account` | DELETE | 注销账户（30 天软删除，可恢复） | ✅ |
| `/api/auth/csrf-token` | GET | 获取 CSRF Token | ✅ |
| `/api/auth/export-my-data` | GET | 导出个人数据（V1.1） | ❌ |

### 3.2 应用 CRUD `/api/apps`

| 端点 | 方法 | 说明 | MVP |
|------|------|------|-----|
| `/api/apps` | GET | 用户的应用列表 | ✅ |
| `/api/apps` | POST | 创建应用 `{ name }` 或 `{ name, template: "login-form" }` → `{ app }`（template 参数可同时创建预置组件和连接） | ✅ |
| `/api/apps/:id` | GET | 查询应用详情 | ✅ |
| `/api/apps/:id` | PUT | 更新 AppDefinition | ✅ |
| `/api/apps/:id` | DELETE | 删除应用 | ✅ |
| `/api/apps/:id/integrity-check` | GET | 完整性校验 → `{ components: IntegrityResult[] }` | ✅ |
| `/api/apps/:id/publish` | POST | 发布应用 → 构建静态包 → CDN | ✅ |
| `/api/apps/:id/unpublish` | POST | 下线应用 | ✅ |
| `/api/apps/:id/snapshots` | GET | 发布快照列表 | ✅ |
| `/api/apps/:id/snapshots/:snapId/rollback` | POST | 回滚到指定快照 | ✅ |
| `/api/apps/:id/submissions` | GET | 提交数据列表（分页+搜索） | ✅ |
| `/api/apps/:id/submissions/export` | GET | 导出提交数据 (CSV/JSON) | ✅ |

### 3.3 组件管理 `/api/components`

| 端点 | 方法 | 说明 | MVP |
|------|------|------|-----|
| `/api/components` | GET | 组件列表（搜索/筛选/排序/分页） | ✅ |
| `/api/components/:id` | GET | 组件详情 | ✅ |
| `/api/components` | POST | 上传新组件（ZIP） | ❌ V1.1 |
| `/api/components/:id` | PUT | 更新组件 | ❌ V1.1 |
| `/api/components/:id/install` | POST | 安装组件到应用 | ✅ |
| `/api/components/:id/uninstall` | POST | 卸载 | ✅ |
| `/api/components/:id/reviews` | GET | 评论列表 | ❌ V1.1 |
| `/api/components/:id/reviews` | POST | 发表评论 | ❌ V1.1 |
| `/api/component-safety/check` | GET | 安全熔断检查 `?ids=cmp-a,cmp-b` | ❌ V1.1 |

### 3.4 AI 服务 `/api/ai`

| 端点 | 方法 | 说明 | MVP |
|------|------|------|-----|
| `/api/ai/generate-connections` | POST | AI 生成连接 `{ components, instruction }` → `{ connections, explanation }` | ✅ |
| `/api/ai/validate-connection` | POST | 静态校验单条连接 | ✅ |
| `/api/ai/usage` | GET | 当前用户今日 AI 使用次数 & 剩余配额 → `{ used, limit, remaining, role }` | ✅ |
| `/api/ai/ide-analyze` | POST | IDE 中代码分析/元数据生成（消耗 Developer 配额） | ✅ |
| `/api/admin/prompt-feedback` | GET | 查询反馈记录（管理员） | ✅ |

### 3.5 Webhook `/api/webhooks`

| 端点 | 方法 | 说明 | MVP |
|------|------|------|-----|
| `/api/webhooks/:appId/receive` | POST | 接收已发布应用的表单提交数据 | ✅ |

### 3.6 通知 `/api/notifications`

| 端点 | 方法 | 说明 | MVP |
|------|------|------|-----|
| `/api/notifications` | GET | 通知列表 `?limit=20&offset=0` | ✅ |
| `/api/notifications/unread-count` | GET | 未读通知数 → `{ count: 3 }` | ✅ |
| `/api/notifications/:id/read` | PUT | 标记单条已读 | ✅ |
| `/api/notifications/mark-all-read` | PUT | 全部已读 | ✅ |
| `/api/notifications/preferences` | GET/PUT | 通知偏好（V1.1） | ❌ |

### 3.7 管理后台 `/api/admin`

| 端点 | 方法 | 说明 | MVP |
|------|------|------|-----|
| `/api/admin/components/pending` | GET | 待审核组件列表 | ✅ |
| `/api/admin/components/:id/audit` | POST | 提交审核结果 `{ action: "approve_t2" \| "approve_t1" \| "reject", note: "..." }` | ✅ |
| `/api/admin/components/:id/safety-flag` | POST | 标记/解除危险 `{ dangerous: true \| false, reason: "...", deadline_days: 7 }` | ✅ |
| `/api/admin/prompt-feedback` | GET | AI 反馈记录查询 | ✅ |
| `/api/admin/users` | GET | 用户列表（V1.1） | ❌ |
| `/api/admin/users/:id/role` | PUT | 修改用户角色（V1.1） | ❌ |
| `/api/admin/analytics` | GET | 平台用量统计（V1.1） | ❌ |
| `/api/admin/reports` | GET | 举报内容管理（V1.1） | ❌ |

### 3.8 导出 `/api/export`

| 端点 | 方法 | 说明 | MVP |
|------|------|------|-----|
| `/api/export/:appId` | GET | 服务端构建并下载 ZIP | ❌ V1.1 |

---

## 4. 认证与授权

### 4.1 JWT 方案（双层验证）

**自有 JWT（HS256）**：MVP 默认方案
```
Access Token:
  Header: { alg: "HS256", typ: "JWT" }
  Payload: { sub: userId, email, role, iat, exp }
  Expiry: 15 minutes
```

**Authing JWT（RS256）**：生产环境推荐（V3.1+）
```
Access Token:
  Header: { alg: "RS256", typ: "JWT" }
  Payload: { sub, email, phone_number, name, ... }
  由 Authing 签发，后端解码验证
```

**中间件验证逻辑**：
```
requireAuth(token):
  1. 尝试 verifyAccessToken(token) → HS256 验证
  2. 失败 → decodeAuthingToken(token) → RS256 解码 payload
  3. 均失败 → 401
```

**Refresh Token**：
- Opaque token stored in DB (refresh_tokens 表)
- Expiry: 7 days
- Rotated on each use

### 4.2 权限中间件执行链——3 个精确阶段

```
HTTP 请求到达
  │
  ├─ [M1] authMiddleware ─────────────────────────────────────────
  │   输入: Authorization header (Bearer <token>)
  │   处理:
  │     M1a: 提取 token → 若无 token → 401 { code: "UNAUTHORIZED" }
  │     M1b: 尝试 HS256 验证（自有 JWT）→ 成功 → 解析 payload → req.user
  │     M1c: M1b 失败 → 尝试 RS256 解码（Authing JWT）→ 成功 → req.user
  │     M1d: 均失败 → 检查 token 是否过期 → 过期 → 401 { code: "TOKEN_EXPIRED" }
  │     M1e: 均失败且未过期 → 401 { code: "UNAUTHORIZED" }
  │   输出: req.user = { userId, email, role, iat, exp }
  │
  ├─ [M2] roleMiddleware(requiredRoles[]) ────────────────────────
  │   输入: req.user.role, requiredRoles
  │   处理:
  │     M2a: 角色层级: Viewer(0) < Builder(1) < Developer(2) < Admin(3) < Owner(4)
  │     M2b: 若 req.user.role >= min(requiredRoles) → 通过
  │     M2c: 若不足 → 403 { code: "FORBIDDEN", detail: "需要 {required} 权限，当前为 {current}" }
  │   输出: 通过 → next() / 拒绝 → 403
  │
  └─ [M3] appOwnershipMiddleware ─────────────────────────────────
      输入: req.user.userId, req.params.appId
      处理:
        M3a: SELECT user_id FROM apps WHERE id = $1
        M3b: 若 app.user_id === req.user.userId → 通过（Owner）
        M3c: 若 req.user.role >= Admin → 通过（管理员可操作任意应用）
        M3d: 否则 → 403 { code: "FORBIDDEN", detail: "无权操作此应用" }
      输出: 通过 → next() / 拒绝 → 403
```

**中间件组合使用示例**：
```javascript
// 创建应用：仅需登录
router.post('/api/apps', authMiddleware, createApp)

// 查询应用：需登录 + 应用归属或管理员
router.get('/api/apps/:id', authMiddleware, appOwnershipMiddleware, getApp)

// 审核组件：需 Admin+
router.post('/api/admin/components/:id/audit', authMiddleware, roleMiddleware(['Admin']), auditComponent)

// 删除用户：需 Owner
router.delete('/api/admin/users/:id', authMiddleware, roleMiddleware(['Owner']), deleteUser)
```

### 4.3 角色与权限速查

| 角色 | level | 核心权限 |
|------|-------|---------|
| Viewer | 0 | 只读查看应用 |
| Builder | 1 | 创建/编辑/发布应用，安装组件 |
| Developer | 2 | Builder + 上传组件到市场 |
| Admin | 3 | Developer + 管理成员、审核组件 |
| Owner | 4 | 完全控制 |

---

## 5. AI 服务集成

### 5.1 API 代理——多 Provider 路由

```
Client → POST /api/ai/generate-connections → Server
  │
  ├─ 检查缓存（Redis key = hash(context + instruction)）
  │   └─ 命中 → 直接返回缓存结果，不计入配额
  │
  ├─ 路由 Provider（基于环境变量 AI_PROVIDER）：
  │   ├─ anthropic → POST https://api.anthropic.com/v1/messages
  │   │     Model: claude-sonnet-4-20250514
  │   │     Headers: x-api-key, anthropic-version: 2023-06-01
  │   │
  │   ├─ openai → POST https://api.openai.com/v1/chat/completions  (V1.1 备选)
  │   │     Model: gpt-4o
  │   │
  │   └─ deepseek → POST https://api.deepseek.com/v1/chat/completions  (V1.1 备选)
  │         Model: deepseek-chat
  │
  ├─ 解析响应 → 提取 connections JSON
  ├─ 静态校验（V1-V6）
  ├─ 写入缓存（TTL 24h）
  └─ Return to client
```

**Provider 切换**：运行时修改环境变量 `AI_PROVIDER` 即可切换，无需重启服务。若当前 Provider 连续 3 次超时或返回 5xx → 自动降级到备选 Provider（V1.1）。

### 5.2 缓存策略

| 缓存键 | TTL | 说明 |
|--------|-----|------|
| `ai:prompt:{hash(context+instruction)}` | 24h | 相同输入命中缓存 |
| `ai:ratelimit:{userId}` | 1min | 每用户每分钟 10 次 |

### 5.3 Prompt 版本管理

- Prompt 文件存放：`prompts/v1.0.0/connector-system.txt`
- 后端启动时加载指定版本（环境变量 `AI_PROMPT_VERSION`）
- 保留最近 5 个版本快照

---

## 6. 组件存储与 CDN

### 6.1 组件产物存储

```
MVP: 本地文件系统 dist/components/{componentId}/{version}/
V1.1: S3 / R2 + CloudFront CDN

文件结构:
components/
├── builtin-button/
│   └── 1.0.0/
│       ├── index.js      # ESM bundle
│       ├── index.d.ts    # TypeScript 声明
│       └── style.css
└── cmp-xxx/
    └── 1.2.0/
        ├── index.js
        └── metadata.json
```

### 6.2 CDN 策略

- 组件产物 URL：`https://cdn.platform.com/components/{componentId}/{version}/index.js`
- Cache-Control: `public, max-age=31536000, immutable`（版本号变更即 URL 变更）
- 已下架组件 CDN 保留至少 12 个月

---

## 7. 应用发布与部署

### 7.1 发布流程——8 个精确子步骤

| # | 步骤 | 输入 | 处理 | 输出 | 失败处理 |
|---|------|------|------|------|---------|
| P1 | **预发布检查** | appId | 检查清单：未命名页面/孤立组件/断连/未配置必填属性 | 通过/问题清单 | 失败 → 返回错误 |
| P2 | **读取定义** | appId | SELECT app_definition_jsonb FROM apps | AppDefinition JSON | DB 错误 → 500 |
| P3 | **解析依赖** | AppDefinition | 遍历 pages.nodes 收集去重 componentId+version | 依赖列表 | 组件缺失 → 标记 |
| P4 | **生成 importmap** | 依赖列表 | 拼接 CDN URL：`{CDN}/components/{id}/{ver}/index.js` | `<script type="importmap">` | — |
| P5 | **构建 HTML** | AppDefinition + importmap | 模板渲染：注入 importmap + root div + main.js | index.html | — |
| P6 | **构建 main.js** | AppDefinition + 运行时 | 内联 JSON + eventBus(3KB) + ConnectionEngine(2KB) | main.js (~10KB gzip) | — |
| P7 | **上传 CDN** | HTML + JS | 上传到 CDN（内容哈希命名）→ 重试 3 次 | CDN URL | 全失败 → 回滚 |
| P8 | **更新状态** | appId, URL | UPDATE status='published' + INSERT publish_snapshot | 成功响应 | DB 失败 → 清理 CDN |

- 超时：60s。P1-P6 约 2s，P7 为主要耗时（5-15s）
- 发布中断恢复：若 P7/P8 失败 → 状态回滚为 draft，已上传文件清理

### 7.2 运行时框架

- React + ReactDOM（CDN 加载，统一版本）
- 平台 eventBus 实现（约 3KB gzipped）
- 连接执行引擎（约 2KB gzipped）
- 总体积 < 50KB gzipped

### 7.3 快照与回滚

- 每次发布自动创建快照
- 最多保留 50 个
- 回滚：选择目标快照 → CDN 替换为目标版本产物

---

## 8. Webhook 与数据持久化

### 8.1 数据流

```
已发布应用 (Form.onSubmit)
  │
  ├─ 1. 存储到 app_submissions 表（默认）
  │
  └─ 2. Webhook 转发（如果已配置）
       ├─ POST {url} with { appId, data, submittedAt }
       ├─ 失败 → 重试 3 次（1min / 5min / 15min 指数退避）
       └─ 3 次全失败 → 标记 webhook_status = 'failed'，保留在平台存储
```

### 8.2 免费版限制

- 每个应用最多 1000 条提交记录
- 超出后拒绝写入，返回 429

---

## 9. 安全基线

### 9.1 速率限制——精确实现规格

**算法**：Fixed Window Counter（MVP）→ Sliding Window Log（V1.1）

**存储**：Redis（key = `ratelimit:{type}:{identifier}:{window}`）

**限制规则**：

| 端点 | 限制 | 窗口 | 标识符 | key 格式 |
|------|------|------|--------|---------|
| `/api/auth/*` | 10 次 | 1 分钟 | IP | `ratelimit:auth:{ip}:{minute}` |
| `/api/auth/*` | 5 次注册 | 1 小时 | IP | `ratelimit:register:{ip}:{hour}` |
| `/api/ai/*` | 10 次 | 1 分钟 | userId | `ratelimit:ai:{userId}:{minute}` |
| 其他 `/api/*` | 100 次 | 1 分钟 | userId | `ratelimit:api:{userId}:{minute}` |

**响应头**（超出限制时）：
```
HTTP 429 Too Many Requests
X-RateLimit-Limit: 10
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1700000060  (Unix timestamp)
Retry-After: 45  (秒)
```

**超限处理**：返回 `{ success: false, error: { code: "RATE_LIMITED", message: "请求过于频繁，请 {Retry-After} 秒后重试" } }`

### 9.2 HTTP 安全头

```typescript
helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'", "https://cdn.platform.com"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      imgSrc: ["'self'", "data:", "https://cdn.platform.com"],
      connectSrc: ["'self'", "https://api.platform.com"],
    },
  },
  hsts: { maxAge: 31536000 },
})
```

### 9.3 CSRF 与会话安全

- **CSRF 防护**：SameSite=Strict Cookie + Origin 头校验（MVP 方案）
- **会话闲置超时**：编辑器连续 2h 无操作后强制刷新重新登录
- **Refresh Token 轮换**：每次使用后颁发新 Token，检测到重复使用立即作废全部 Token
- **密码策略**：bcrypt (cost 12)，最少 8 位含字母+数字

### 9.4 输入校验

- 所有 API 入参使用 Zod / Joi schema 校验
- SQL 注入防护：使用参数化查询（pg driver）
- XSS 防护：输出转义（前端组件沙箱 + CSP）
- 文件上传：限制大小 10MB，仅允许 `.zip` + `.png` + `.jpg`

### 9.5 数据加密

- 密码：bcrypt (cost factor 12)
- 传输：HTTPS/TLS 1.3
- 敏感字段（API Key）：AES-256-GCM 应用层加密

---

## 10. 离线与容错 🔵 V1.1

| 服务不可用 | 影响 | 降级措施 |
|-----------|------|---------|
| LLM API | AI 粘合 | 提示"AI 服务暂时不可用"，手动连接正常 |
| Stripe API | 支付 | 支付失败，已发布组件/应用不受影响 |
| CDN | 组件加载 | 已缓存组件正常，新组件显示占位符 |
| 主数据库 | 全部 | 只读模式，允许编辑但禁止保存 |

---

## 11. MVP 范围

| 功能 | MVP | V1.1+ |
|------|-----|-------|
| 用户注册/登录 (JWT) | ✅ | — |
| 应用 CRUD API | ✅ | — |
| AppDefinition JSONB 存储 | ✅ | — |
| 完整性校验 API | ✅ | — |
| AI 代理 + 缓存 | ✅ | — |
| Prompt 版本管理 | ✅ | — |
| 组件注册表 API（只读） | ✅ | — |
| 组件安装 API | ✅ | — |
| 应用发布 + CDN | ✅ | — |
| 发布快照 + 回滚 | ✅ | — |
| Webhook 转发 | ✅ | — |
| 内置存储 (app_submissions) | ✅ | — |
| 安全头 + 速率限制 | ✅ | — |
| 第三方组件上传 | ❌ | V1.1 |
| Stripe 支付 | ❌ | V1.1 |
| Elasticsearch | ❌ | V1.1 |
| 服务端 ZIP 构建 | ❌ | V1.1 |
| 离线编辑 | ❌ | V1.1 |
| 消息队列 | ❌ | V1.1 |
| CDN (CloudFront) | ❌ | V1.1 |

---

## 12. 环境变量

```bash
# Server
PORT=3001
NODE_ENV=development

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/aituozhuai
REDIS_URL=redis://localhost:6379

# Auth
JWT_SECRET=your-secret-key
JWT_REFRESH_SECRET=your-refresh-secret

# AI
# MVP 使用 Anthropic Claude API (Sonnet 4) 作为主 Provider
# V1.1 可切换备选：DeepSeek / OpenAI GPT-4o
ANTHROPIC_API_KEY=sk-ant-xxx
# OPENAI_API_KEY=sk-xxx         # V1.1 备选
# DEEPSEEK_API_KEY=sk-xxx       # V1.1 备选
AI_PROVIDER=anthropic
AI_PROMPT_VERSION=v1.0.0

# Storage
UPLOAD_DIR=./uploads
CDN_BASE_URL=https://cdn.platform.com

# Limits
RATE_LIMIT_WINDOW_MS=60000
RATE_LIMIT_MAX_REQUESTS=100
MAX_UPLOAD_SIZE_MB=10
MAX_SNAPSHOTS_PER_APP=50
MAX_SUBMISSIONS_FREE=1000

# Webhook
WEBHOOK_MAX_RETRIES=3
WEBHOOK_RETRY_DELAYS=60000,300000,900000
```

---

## 13. 运维与生产就绪

### 13.1 数据库迁移工具

- **框架**：Knex.js 或 node-pg-migrate（MVP）
- 迁移脚本目录：`migrations/`，按时间戳命名（`20260501_001_init.sql`）
- 每个迁移含 `up` 和 `down`（可逆迁移）
- 迁移在部署前自动执行（CI/CD pipeline 或启动脚本）
- 生产环境迁移需手动确认（防止自动执行破坏性变更）

### 13.2 数据库备份

- **自动备份**：PostgreSQL `pg_dump` 每日凌晨 3:00（UTC+8）
- **保留策略**：最近 7 天每日保留 + 最近 4 周每周保留 + 最近 12 月每月保留
- **异地备份**（V1.1）：备份文件同步到 S3/R2
- **恢复演练**：每季度一次备份恢复演练
- **PITR**（V1.1）：Point-in-Time Recovery（PostgreSQL WAL 归档）

### 13.3 CDN 缓存失效

| 场景 | 失效策略 |
|------|---------|
| 组件发布新版本 | 新版本使用新 URL（含版本号），旧版本 CDN 缓存不变 |
| 应用重新发布 | CDN 静态包使用内容哈希命名 → 新文件名自然绕过缓存 |
| 组件下架（安全原因） | 主动清除 CDN 缓存（CloudFront invalidation / API） |
| 组件下架（非安全原因） | CDN 缓存保留 12 个月，不清除 |

- MVP 使用文件名哈希策略（`app-{contentHash}.js`），避免主动 invalidation
- 仅安全下架场景需要主动清除

### 13.4 组件 ESM Bundle 构建管线

组件上传后的服务端构建流程：

```
开发者上传组件 ZIP
  │
  ├─ 解压到临时目录
  ├─ 校验文件结构（dist/ + metadata.json + preview.png）
  ├─ 安全扫描（ESLint + npm audit + 网络/DOM/存储检查）
  │
  ├─ 若源码（src/）存在 → 构建 ESM bundle
  │   ├─ npm install (peerDeps 从平台全局 registry 获取)
  │   ├─ vite build --mode library
  │   └─ 产物输出到 dist/
  │
  ├─ 若仅 dist/ 存在 → 跳过构建，直接使用
  │
  ├─ 产物上传到 CDN（components/{componentId}/{version}/）
  ├─ metadata.json 写入组件注册表（components 表）
  └─ 清理临时目录
```

- 构建超时：120s（超时则拒绝上传）
- 构建日志：保留 30 天，开发者可查看
- 产物大小限制：单个组件 < 500KB（不含宿主依赖 React/ReactDOM）

### 13.5 LLM API 成本估算

| 场景 | 模型 | 每次调用估算 |
|------|------|------------|
| AI 连接生成（缓存未命中） | Claude Sonnet 4 | ~$0.01-0.03（~1K input + ~500 output tokens） |
| AI 连接生成（缓存命中） | — | $0（Redis 缓存） |
| 静态校验 | 后端纯逻辑 | $0 |

**每日成本估算（MVP，100 DAU）**：
- 假设每 Builder 日均 5 次 AI 调用，缓存命中率 40%
- 实际 API 调用：100 × 5 × 60% = 300 次/天
- 日成本：300 × $0.02 ≈ **$6/天**
- 月成本：**~$180/月**

**成本控制策略**：
- Redis 缓存 TTL 24h（相同输入不重复调用）
- Builder 每日 10 次配额（防滥用）
- Prompt 精简（控制 input tokens）
- 监控 LLM API 日消耗，设置告警阈值（$10/天）

### 13.6 生产监控

| 监控维度 | 指标 | 告警阈值 | MVP |
|------|------|---------|-----|
| API 可用性 | HTTP 5xx 错误率 | > 1% / 5min | ✅ |
| API 延迟 | P95 响应时间 | > 2s | ✅ |
| AI 延迟 | P95 LLM 调用时间 | > 8s | ✅ |
| 数据库 | 连接池使用率 | > 80% | ✅ |
| LLM 成本 | 日消耗 | > $10/天 | ✅ |
| 磁盘 | 上传目录使用率 | > 80% | ✅ |
| 应用发布 | 发布失败率 | > 5% / 小时 | V1.1 |
| 组件构建 | 构建失败率 | > 10% / 小时 | V1.1 |

- MVP 使用简单的健康检查端点 `/api/health`（返回 DB/Redis/AI API 连接状态）
- 日志输出到 stdout → 通过日志采集工具（V1.1 Datadog/ELK）聚合
- V1.1 增加 Grafana 仪表盘 + Prometheus 指标暴露

### 13.7 健康检查端点

```
GET /api/health
Response:
{
  "status": "ok",        // ok / degraded / down
  "uptime": 86400,
  "checks": {
    "database": "ok",
    "redis": "ok",
    "ai_api": "ok"
  },
  "version": "1.0.0"
}
```

- `degraded`：部分服务不可用但核心功能正常（如 AI API 超时）
- `down`：核心服务不可用（如数据库断连）

### 13.8 Webhook 可靠性

**幂等性**：每个 Webhook 请求携带唯一 `X-Webhook-Id`（UUID v7），接收方可通过此 ID 实现幂等处理。

**签名验证**：每个 Webhook 请求携带 `X-Webhook-Signature` 头：
```
X-Webhook-Signature: t=1700000000,v1=sha256_hmac_of_body
```
- 使用 HMAC-SHA256，密钥为 Builder 在应用设置中配置的 Webhook Secret
- 接收方可验证请求确实来自平台（防伪造）

**重试策略**：
| 尝试 | 延迟 | 说明 |
|------|------|------|
| 第 1 次 | 即时 | 原始请求 |
| 第 2 次 | 1 分钟后 | 首次重试 |
| 第 3 次 | 5 分钟后 | 二次重试 |
| 第 4 次 | 15 分钟后 | 最后一次重试 |
| 全部失败 | — | 数据保留在 `app_submissions` 表中，标记 `webhook_status: 'failed'` |

- 重试期间若收到 HTTP 2xx → 标记成功，停止重试
- 重试期间若收到 HTTP 4xx（非 429）→ 不重试（客户端错误，重试无意义）
- Builder 可在后台手动重新发送失败的 Webhook

### 13.9 Importmap 规范

已发布应用的 HTML 入口使用 [Import Map](https://github.com/WICG/import-maps) 加载组件：

```html
<script type="importmap">
{
  "imports": {
    "react": "https://cdn.platform.com/react/18.3.1/index.js",
    "react-dom": "https://cdn.platform.com/react-dom/18.3.1/index.js",
    "builtin-button": "https://cdn.platform.com/components/builtin-button/1.0.0/index.js",
    "builtin-input": "https://cdn.platform.com/components/builtin-input/1.0.0/index.js",
    "builtin-card": "https://cdn.platform.com/components/builtin-card/1.0.0/index.js",
    "builtin-list": "https://cdn.platform.com/components/builtin-list/1.0.0/index.js",
    "builtin-modal": "https://cdn.platform.com/components/builtin-modal/1.0.0/index.js",
    "builtin-form": "https://cdn.platform.com/components/builtin-form/1.0.0/index.js"
  }
}
</script>
```

- CDN URL 格式：`https://cdn.platform.com/components/{componentId}/{version}/index.js`
- React/ReactDOM 使用单一共享版本（由平台统一提供），所有组件通过 importmap 引用
- 组件内部通过 `import { Button } from 'builtin-button'` 引用其他组件
- CDN 响应头：`Cache-Control: public, max-age=31536000, immutable`
- 编辑器使用动态 importmap（运行时注入），已发布应用使用静态 importmap（构建时生成）

### 13.10 邮件通知模板

平台在以下场景发送邮件（MVP 使用简单的 SMTP 发送，V1.1 集成邮件服务）：

| 场景 | 邮件类型 | MVP |
|------|---------|-----|
| 注册欢迎 | 欢迎使用平台 + 快速入门链接 | ✅ |
| 密码重置 | 重置链接（有效期 1h） | ✅ |
| 账户注销确认 | 注销确认 + 30 天恢复说明 | ✅ |
| 组件被标记危险 | 紧急通知：组件名 + 原因 + 替换期限 | V1.1 |
| 组件下架通知 | 组件名 + 替代建议 | V1.1 |
| 开发者新组件上架 | 关注者通知 | V1.1 |
| 提现状态变更 | 提现成功/失败 | V1.1 |

**邮件发送方式（MVP）**：
- SMTP（nodemailer），配置 SMTP 服务器地址和认证
- 邮件内容为纯文本 + 简单 HTML
- 发送失败时记录日志（不重试，避免邮件轰炸）

### 13.11 已发布应用 Builder 分析

Builder 在应用管理后台查看应用的使用数据：

| 指标 | 说明 | MVP |
|------|------|-----|
| PV（页面浏览量） | 应用被访问的总次数 | V1.1 |
| UV（独立访客） | 去重后的访问用户数 | V1.1 |
| 表单提交量 | 按天聚合的提交数量 | ✅ |
| 组件交互热力图 | 哪些按钮/组件被交互最多 | V1.1 |
| 平均停留时长 | 访问者在应用中的停留时间 | V1.1 |

- MVP 阶段：Builder 在应用后台查看提交数据列表（分页+搜索+CSV/JSON 导出）
- V1.1：增加图表可视化（折线图+柱状图）
- 数据保留 30 天

### 13.12 GDPR/隐私合规基线

**Cookie 使用**：
- MVP 仅使用必要的认证 Cookie（JWT Token），无需 Cookie 同意横幅
- 不使用第三方追踪、广告 Cookie
- V1.1 若增加分析追踪 → 需添加 Cookie 同意弹窗

**数据处理**：
- 用户数据存储于 PostgreSQL，加密传输（HTTPS/TLS 1.3）
- 密码 bcrypt 哈希存储，不可逆
- 用户可随时导出个人数据（V1.1）
- 用户可随时注销账户（30 天软删除，可恢复）

**数据保护协议（DPA）**（V1.1）：
- 为企业客户提供标准 DPA 签署流程
- 数据存储地域：默认中国境内，可选海外节点

### 13.13 定时清理任务

| # | 任务 | 频率 | 处理 |
|---|------|------|------|
| C1 | **清理过期通知** | 每日 03:00 | `DELETE FROM notifications WHERE (is_read AND created_at < NOW() - INTERVAL '30 days') OR created_at < NOW() - INTERVAL '90 days'` |
| C2 | **清理过期提交数据** | 每日 03:30 | `DELETE FROM app_submissions WHERE created_at < NOW() - INTERVAL '90 days'` |
| C3 | **清理过期密码重置 Token** | 每日 04:00 | `DELETE FROM password_reset_tokens WHERE expires_at < NOW() OR used_at IS NOT NULL` |
| C4 | **清理过期 prompt_feedback** | 每日 04:30 | `DELETE FROM prompt_feedback WHERE created_at < NOW() - INTERVAL '180 days'` |
| C5 | **清理旧发布快照（超 50 个）** | 每日 05:00 | 每个应用保留最新 50 个，删除更旧的 |
| C6 | **清理旧草稿快照（超 20 个）** | 每日 05:30 | 每个应用保留最新 20 个，删除更旧的 |
| C7 | **数据库备份** | 每日 03:00 | pg_dump → 保留 7 天每日 + 4 周每周 + 12 月每月 |

### 13.14 环境管理

| 环境 | 用途 | 配置来源 |
|------|------|---------|
| development | 本地开发 | `.env.development` |
| staging | 预发布验证 | `.env.staging`（CI/CD 注入） |
| production | 生产环境 | 环境变量（K8s Secrets / 云平台配置） |

- 生产环境密钥（API Key、JWT Secret、DB 密码）**绝不**出现在代码仓库中
- `.env` 文件加入 `.gitignore`
- CI/CD pipeline 注入环境变量或从 Secret Manager 读取

---

## 版本历史

| 版本 | 日期 | 修改内容 |
|------|------|---------|
| V1.0 | 2026-05-01 | 从主 PRD V2.2 + User Stories 提取整合后端架构内容；补充完整数据库 DDL、API 端点全集、安全基线、环境变量 |
| V1.1 | 2026-05-01 | 第二十四轮认证升级：§4.1 JWT 验证改为双层（HS256 + Authing RS256）；增加 requireAuth 中间件逻辑描述 |
| V2.0 | 2026-05-02 | 第三十一~三十四轮后端完善：28 API 端点全覆盖（应用发布/快照回滚/提交导出/组件管理/AI 反馈/安全检测/归档）；请求日志中间件；双层 Token 验证；Auth 防爆破；分页搜索标准化；MemoryStore 7 数据集合 |
