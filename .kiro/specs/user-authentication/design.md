# 用户认证系统 - 设计文档

## 简介

本文档描述了用户认证系统的技术设计。

## 系统架构

### 架构图

```
┌─────────────────────────────────────────┐
│         客户端应用                       │
│    (Web / Mobile / Desktop)             │
└────────────────┬────────────────────────┘
                 │ HTTPS
                 ▼
┌─────────────────────────────────────────┐
│         API 网关                         │
│    (速率限制、日志、监控)               │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────┐
│      认证服务                            │
│  ┌──────────────────────────────────┐  │
│  │  登录 / 注册 / 密码重置          │  │
│  │  会话管理 / 2FA                  │  │
│  └──────────────────────────────────┘  │
└────────────────┬────────────────────────┘
                 │
        ┌────────┴────────┐
        ▼                 ▼
    ┌────────┐      ┌──────────┐
    │ 数据库 │      │ 缓存     │
    │(用户) │      │(会话)    │
    └────────┘      └──────────┘
```

## 数据模型

### User 表

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  username VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  is_active BOOLEAN DEFAULT false,
  is_verified BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  last_login_at TIMESTAMP,
  INDEX idx_email (email),
  INDEX idx_username (username)
);
```

### Session 表

```sql
CREATE TABLE sessions (
  id UUID PRIMARY KEY,
  user_id UUID NOT NULL,
  token VARCHAR(500) NOT NULL,
  expires_at TIMESTAMP NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  ip_address VARCHAR(45),
  user_agent TEXT,
  FOREIGN KEY (user_id) REFERENCES users(id),
  INDEX idx_user_id (user_id),
  INDEX idx_expires_at (expires_at)
);
```

### PasswordReset 表

```sql
CREATE TABLE password_resets (
  id UUID PRIMARY KEY,
  user_id UUID NOT NULL,
  token VARCHAR(500) NOT NULL,
  expires_at TIMESTAMP NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  used_at TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id),
  INDEX idx_user_id (user_id),
  INDEX idx_expires_at (expires_at)
);
```

## API 端点

### 登录

```
POST /api/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}

Response 200:
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "username": "username"
  }
}
```

### 注册

```
POST /api/auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "username": "username",
  "password": "password123",
  "confirmPassword": "password123"
}

Response 201:
{
  "message": "Registration successful. Please check your email.",
  "user": {
    "id": "uuid",
    "email": "user@example.com"
  }
}
```

### 密码重置请求

```
POST /api/auth/forgot-password
Content-Type: application/json

{
  "email": "user@example.com"
}

Response 200:
{
  "message": "Password reset link sent to your email"
}
```

### 密码重置

```
POST /api/auth/reset-password
Content-Type: application/json

{
  "token": "reset-token",
  "newPassword": "newpassword123"
}

Response 200:
{
  "message": "Password reset successful"
}
```

## 安全考虑

### 密码安全
- 使用 bcrypt 加密密码（salt rounds: 10）
- 密码最少 8 个字符
- 密码必须包含大小写字母和数字

### 令牌安全
- JWT 令牌使用 HS256 算法
- 令牌有效期 1 小时
- 刷新令牌有效期 7 天

### 速率限制
- 登录尝试：5 次/分钟
- 注册：3 次/小时
- 密码重置：3 次/小时

### 其他安全措施
- 所有通信使用 HTTPS
- 实现 CORS 防护
- 实现 CSRF 令牌
- 记录所有认证事件

## 技术栈

- **后端**：Node.js + Express
- **数据库**：PostgreSQL
- **缓存**：Redis
- **认证**：JWT
- **密码加密**：bcrypt
- **邮件服务**：SendGrid / AWS SES

## 部署架构

```
┌──────────────────────────────────────┐
│      负载均衡器 (Nginx)              │
└──────────────────┬───────────────────┘
                   │
        ┌──────────┼──────────┐
        ▼          ▼          ▼
    ┌────────┐ ┌────────┐ ┌────────┐
    │ 应用1  │ │ 应用2  │ │ 应用3  │
    └────────┘ └────────┘ └────────┘
        │          │          │
        └──────────┼──────────┘
                   ▼
        ┌──────────────────────┐
        │   PostgreSQL 主库    │
        │   (读写)             │
        └──────────────────────┘
                   │
        ┌──────────┴──────────┐
        ▼                     ▼
    ┌────────┐           ┌────────┐
    │ 从库1  │           │ 从库2  │
    │(只读) │           │(只读) │
    └────────┘           └────────┘
```

## 监控和日志

### 关键指标
- 登录成功率
- 平均响应时间
- 错误率
- 活跃会话数

### 日志记录
- 所有登录尝试
- 所有注册
- 所有密码重置
- 所有会话创建/销毁
- 所有安全事件

## 扩展计划

1. **社交登录**：支持 Google、GitHub、Facebook 登录
2. **生物识别**：支持指纹和面部识别
3. **单点登录（SSO）**：支持企业 SSO
4. **审计日志**：详细的审计跟踪
