# 支付系统 - 设计文档

## 简介

本文档描述了支付系统的技术设计。

## 系统架构

### 架构图

```
┌──────────────────────────────────────┐
│      客户端应用                       │
│   (Web / Mobile)                     │
└────────────────┬─────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────┐
│      支付网关                         │
│  (Stripe / PayPal / Alipay)          │
└────────────────┬─────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────┐
│      支付服务                         │
│  ┌──────────────────────────────┐   │
│  │ 订单处理 / 支付处理          │   │
│  │ 退款处理 / 发票生成          │   │
│  └──────────────────────────────┘   │
└────────────────┬─────────────────────┘
                 │
        ┌────────┴────────┐
        ▼                 ▼
    ┌────────┐      ┌──────────┐
    │ 数据库 │      │ 消息队列 │
    │(订单) │      │(异步处理)│
    └────────┘      └──────────┘
```

## 数据模型

### Order 表

```sql
CREATE TABLE orders (
  id UUID PRIMARY KEY,
  user_id UUID NOT NULL,
  order_number VARCHAR(50) UNIQUE NOT NULL,
  total_amount DECIMAL(10, 2) NOT NULL,
  currency VARCHAR(3) DEFAULT 'USD',
  status VARCHAR(20) DEFAULT 'pending',
  payment_method VARCHAR(50),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id),
  INDEX idx_user_id (user_id),
  INDEX idx_status (status)
);
```

### Payment 表

```sql
CREATE TABLE payments (
  id UUID PRIMARY KEY,
  order_id UUID NOT NULL,
  amount DECIMAL(10, 2) NOT NULL,
  currency VARCHAR(3),
  status VARCHAR(20),
  payment_method VARCHAR(50),
  transaction_id VARCHAR(100),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (order_id) REFERENCES orders(id),
  INDEX idx_order_id (order_id)
);
```

### Invoice 表

```sql
CREATE TABLE invoices (
  id UUID PRIMARY KEY,
  order_id UUID NOT NULL,
  invoice_number VARCHAR(50) UNIQUE NOT NULL,
  total_amount DECIMAL(10, 2),
  tax_amount DECIMAL(10, 2),
  status VARCHAR(20),
  issued_at TIMESTAMP,
  due_at TIMESTAMP,
  FOREIGN KEY (order_id) REFERENCES orders(id),
  INDEX idx_order_id (order_id)
);
```

## API 端点

### 创建订单

```
POST /api/orders
Content-Type: application/json

{
  "items": [
    {
      "product_id": "uuid",
      "quantity": 2,
      "price": 29.99
    }
  ],
  "shipping_address": {
    "street": "123 Main St",
    "city": "New York",
    "state": "NY",
    "zip": "10001"
  }
}

Response 201:
{
  "id": "uuid",
  "order_number": "ORD-2026-001",
  "total_amount": 59.98,
  "status": "pending"
}
```

### 处理支付

```
POST /api/payments
Content-Type: application/json

{
  "order_id": "uuid",
  "payment_method": "credit_card",
  "amount": 59.98,
  "currency": "USD",
  "card": {
    "number": "4242424242424242",
    "exp_month": 12,
    "exp_year": 2025,
    "cvc": "123"
  }
}

Response 200:
{
  "id": "uuid",
  "status": "completed",
  "transaction_id": "txn_123456"
}
```

### 申请退款

```
POST /api/refunds
Content-Type: application/json

{
  "payment_id": "uuid",
  "amount": 59.98,
  "reason": "customer_request"
}

Response 201:
{
  "id": "uuid",
  "status": "processing",
  "refund_amount": 59.98
}
```

### 获取发票

```
GET /api/invoices/{order_id}

Response 200:
{
  "id": "uuid",
  "invoice_number": "INV-2026-001",
  "order_id": "uuid",
  "total_amount": 59.98,
  "tax_amount": 4.99,
  "status": "issued",
  "issued_at": "2026-01-19T10:00:00Z"
}
```

## 支付流程

### 支付处理流程

```
1. 用户提交订单
   ↓
2. 创建订单记录
   ↓
3. 用户输入支付信息
   ↓
4. 验证支付信息
   ↓
5. 调用支付网关
   ↓
6. 处理支付结果
   ↓
7. 更新订单状态
   ↓
8. 生成发票
   ↓
9. 发送确认邮件
```

## 安全考虑

### 数据安全
- 使用 TLS 1.2+ 加密所有通信
- 不存储完整的信用卡信息
- 使用 tokenization 处理支付数据
- 实现 PCI DSS 合规

### 支付安全
- 实现 3D Secure 验证
- 实现 CVV 验证
- 实现 AVS（地址验证系统）
- 实现欺诈检测

### 访问控制
- 实现基于角色的访问控制
- 记录所有支付操作
- 实现审计日志

## 技术栈

- **后端**：Node.js + Express
- **数据库**：PostgreSQL
- **消息队列**：RabbitMQ / Kafka
- **支付网关**：Stripe / PayPal
- **缓存**：Redis
- **文档生成**：PDFKit

## 监控和告警

### 关键指标
- 支付成功率
- 平均支付时间
- 退款处理时间
- 系统可用性

### 告警规则
- 支付失败率 > 5%
- 支付响应时间 > 5 秒
- 系统可用性 < 99.9%
