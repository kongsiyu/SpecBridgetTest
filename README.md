# SpecBridge E2E 测试项目

这是一个用于测试 SpecBridge 端到端功能的项目。

## 项目结构

```
SpecBridgeTest/
├── .kiro/
│   └── specs/
│       ├── user-authentication/
│       │   ├── requirements.md
│       │   ├── design.md
│       │   └── tasks.md
│       └── payment-system/
│           ├── requirements.md
│           ├── design.md
│           └── tasks.md
├── .specbridge.yaml          # SpecBridge 配置（需要创建）
├── README.md                 # 本文件
└── SETUP.md                  # 设置说明
```

## 快速开始

### 1. 初始化配置

```bash
cd SpecBridgeTest
specbridge init
```

### 2. 编辑配置文件

编辑 `.specbridge.yaml`，配置 GitHub 目标：

```yaml
version: "1.0"

source:
  type: kiro
  path: .kiro/specs

targets:
  - name: github-test
    type: github
    enabled: true
    config:
      owner: your-github-username
      repo: specbridge-test
      token: ${GITHUB_TOKEN}
      authMethod: token
      addComments: true
    mapping:
      requirements: issue
      tasks: issue
```

### 3. 设置环境变量

```bash
export GITHUB_TOKEN="your-personal-access-token"
```

### 4. 执行同步

```bash
# 模拟同步（预览）
specbridge sync --dry-run

# 实际同步
specbridge sync --verbose

# 查看状态
specbridge status
```

## 测试规格

项目包含两个测试规格：

### 1. 用户认证系统 (user-authentication)

- **需求**：用户登录、用户注册、密码重置
- **设计**：JWT 认证、密码加密、会话管理
- **任务**：创建登录 API、实现注册、添加密码重置

### 2. 支付系统 (payment-system)

- **需求**：支付处理、订单管理、发票生成
- **设计**：支付网关集成、数据库设计、安全考虑
- **任务**：集成支付网关、创建订单 API、生成发票

## 测试步骤

参考 [SETUP.md](./SETUP.md) 了解详细的测试步骤。

## 验证清单

- [ ] 初始化配置成功
- [ ] 首次同步创建了所有 Issues
- [ ] GitHub Issues 显示正确的标题和描述
- [ ] Issues 包含正确的标签
- [ ] Issues 状态正确（打开/关闭）
- [ ] 修改规格后，Issues 正确更新
- [ ] 更新时添加了同步评论
- [ ] 同步评论包含变更详情
- [ ] 同步状态文件正确生成
- [ ] 同步粒度选项正常工作
- [ ] 干运行模式不修改任何内容
- [ ] 详细模式显示详细日志

## 故障排除

如遇到问题，请参考 [E2E_TESTING.md](../docs/E2E_TESTING.md) 中的故障排除部分。

## 清理

完成测试后，清理测试数据：

```bash
# 删除本地同步状态
rm -r .specbridge/

# 删除配置文件（可选）
rm .specbridge.yaml

# 在 GitHub 上删除测试 Issues（手动操作）
```

## 相关文档

- [E2E 测试指南](../docs/E2E_TESTING.md)
- [配置参考](../docs/CONFIGURATION.md)
- [CLI 使用指南](../docs/CLI_USAGE.md)
