# SpecBridgeTest 项目信息

## 项目概述

**SpecBridgeTest** 是一个完整的 E2E 测试项目，用于验证 SpecBridge CLI 工具的所有功能。

## 项目结构

```
SpecBridgeTest/
├── .kiro/
│   └── specs/
│       ├── user-authentication/
│       │   ├── requirements.md      # 5 个需求
│       │   ├── design.md            # 技术设计
│       │   └── tasks.md             # 14 个任务
│       └── payment-system/
│           ├── requirements.md      # 5 个需求
│           ├── design.md            # 技术设计
│           └── tasks.md             # 15 个任务
├── .specbridge.yaml                 # SpecBridge 配置（需要创建）
├── .specbridge/                     # 同步状态（自动生成）
│   └── sync-state.json
├── README.md                        # 项目说明
├── SETUP.md                         # 详细设置指南
├── QUICK_START.md                   # 快速开始指南
├── PROJECT_INFO.md                  # 本文件
└── .gitignore                       # Git 忽略规则
```

## 测试规格详情

### 1. 用户认证系统 (user-authentication)

**目标**：测试 SpecBridge 对复杂认证系统规格的处理能力

**包含内容**：
- **需求**：5 个
  - 用户登录
  - 用户注册
  - 密码重置
  - 会话管理
  - 两因素认证

- **设计**：
  - 系统架构
  - 数据模型（User、Session、PasswordReset 表）
  - API 端点设计
  - 安全考虑

- **任务**：14 个
  - 项目初始化（4 个）
  - 数据库设计（4 个）
  - 认证 API（4 个）
  - 会话管理（3 个）
  - 安全性（4 个）
  - 测试（3 个）
  - 部署（4 个）

**任务状态分布**：
- 待做：11 个
- 进行中：1 个
- 完成：2 个

### 2. 支付系统 (payment-system)

**目标**：测试 SpecBridge 对大型电商系统规格的处理能力

**包含内容**：
- **需求**：5 个
  - 支付处理
  - 订单管理
  - 发票生成
  - 退款处理
  - 报表和分析

- **设计**：
  - 系统架构
  - 数据模型（Order、Payment、Invoice 表）
  - API 端点设计
  - 支付流程
  - 安全考虑

- **任务**：15 个
  - 项目初始化（4 个）
  - 订单管理（4 个）
  - 支付处理（4 个）
  - 退款和发票（4 个）
  - 报表和分析（4 个）
  - 测试（3 个）
  - 部署（4 个）

**任务状态分布**：
- 待做：13 个
- 进行中：1 个
- 完成：1 个

## 测试场景

### 场景 1：首次同步

**目标**：验证 SpecBridge 能够正确创建 GitHub Issues

**步骤**：
1. 初始化配置
2. 执行 `specbridge sync --dry-run` 预览
3. 执行 `specbridge sync` 实际同步
4. 验证 GitHub Issues 创建

**预期结果**：
- 创建 29 个 Issues（14 + 15）
- 所有 Issues 包含正确的标题和描述
- 所有 Issues 包含 `specbridge:task-id:*` 标签
- 所有 Issues 状态正确

### 场景 2：修改规格并重新同步

**目标**：验证 SpecBridge 能够正确更新 GitHub Issues

**步骤**：
1. 修改任务状态（标记为完成或进行中）
2. 修改任务标题或描述
3. 执行 `specbridge sync` 重新同步
4. 验证 GitHub Issues 更新

**预期结果**：
- Issues 状态更新（打开/关闭）
- Issues 标题和描述更新
- 添加同步评论
- 评论中显示变更内容

### 场景 3：同步粒度控制

**目标**：验证 SpecBridge 的同步粒度选项

**步骤**：
1. 执行 `specbridge sync --scope tasks` 仅同步任务
2. 执行 `specbridge sync --scope requirements` 仅同步需求
3. 执行 `specbridge sync --scope single --id task-1` 同步单个项目
4. 执行 `specbridge sync --dry-run` 模拟同步

**预期结果**：
- 每个选项都能正确过滤数据
- 干运行模式不修改任何内容
- 同步结果正确

### 场景 4：同步状态持久化

**目标**：验证 SpecBridge 能够正确追踪同步状态

**步骤**：
1. 执行首次同步
2. 查看 `.specbridge/sync-state.json`
3. 执行第二次同步
4. 验证状态文件更新

**预期结果**：
- 状态文件包含所有同步的 ID 映射
- 映射关系正确
- 重新同步时不创建重复的 Issues

## 测试检查清单

### 初始化和配置
- [ ] 成功运行 `specbridge init`
- [ ] 配置文件创建正确
- [ ] 环境变量设置正确

### 首次同步
- [ ] 模拟同步显示正确的数量
- [ ] 实际同步成功
- [ ] GitHub Issues 创建正确
- [ ] Issues 标题和描述正确
- [ ] Issues 标签正确
- [ ] Issues 状态正确

### 修改和重新同步
- [ ] 修改规格文件
- [ ] 重新同步成功
- [ ] Issues 更新正确
- [ ] 添加同步评论
- [ ] 评论包含变更详情

### 同步粒度
- [ ] `--scope tasks` 正常工作
- [ ] `--scope requirements` 正常工作
- [ ] `--scope single` 正常工作
- [ ] `--dry-run` 不修改任何内容

### 状态管理
- [ ] 状态文件正确生成
- [ ] 状态文件包含正确的映射
- [ ] 重新同步时使用状态文件
- [ ] 不创建重复的 Issues

### 其他功能
- [ ] `specbridge status` 显示正确的状态
- [ ] `--verbose` 显示详细日志
- [ ] 错误处理正确
- [ ] 性能满足要求

## 测试数据统计

| 指标 | 数值 |
|------|------|
| 总规格数 | 2 |
| 总需求数 | 10 |
| 总任务数 | 29 |
| 总 Issues 数 | 29 |
| 预期同步时间 | < 30 秒 |

## 环境要求

- **Node.js**：18+
- **SpecBridge**：0.1.0+
- **GitHub 账户**：已验证
- **GitHub 令牌**：有 `repo` 权限
- **测试仓库**：已创建

## 快速命令参考

```bash
# 初始化
specbridge init

# 同步
specbridge sync                    # 完整同步
specbridge sync --dry-run          # 模拟同步
specbridge sync --verbose          # 详细日志
specbridge sync --scope tasks      # 仅同步任务
specbridge sync --scope requirements # 仅同步需求

# 查看状态
specbridge status

# 查看配置
cat .specbridge.yaml

# 查看同步状态
cat .specbridge/sync-state.json
```

## 文档导航

- [快速开始](./QUICK_START.md) - 5 分钟快速开始
- [详细设置](./SETUP.md) - 完整的设置和测试步骤
- [项目说明](./README.md) - 项目概述
- [E2E 测试指南](../docs/E2E_TESTING.md) - 完整的测试指南
- [配置参考](../docs/CONFIGURATION.md) - 配置文件参考
- [CLI 使用指南](../docs/CLI_USAGE.md) - CLI 命令参考

## 支持和反馈

如遇到问题或有建议，请：

1. 查看 [E2E 测试指南](../docs/E2E_TESTING.md) 中的故障排除部分
2. 检查 GitHub Issues
3. 提交新的 Issue 或 Pull Request

## 许可证

MIT License - 详见 LICENSE 文件

---

**项目创建日期**：2026-01-19

**最后更新**：2026-01-19

**版本**：1.0.0
