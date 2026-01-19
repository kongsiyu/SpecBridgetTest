# SpecBridge E2E 测试 - 快速开始

## 5 分钟快速开始

### 1. 准备工作

```bash
# 确保已安装 SpecBridge
specbridge --version

# 设置 GitHub 令牌
export GITHUB_TOKEN="your-personal-access-token"
```

### 2. 进入项目目录

```bash
cd SpecBridgeTest
```

### 3. 初始化配置

```bash
specbridge init
```

### 4. 编辑配置文件

编辑 `.specbridge.yaml`，修改以下内容：

```yaml
targets:
  - name: github-test
    type: github
    enabled: true
    config:
      owner: YOUR_GITHUB_USERNAME  # 改为你的用户名
      repo: specbridge-test        # 改为你的仓库名
      token: ${GITHUB_TOKEN}
```

### 5. 执行同步

```bash
# 模拟同步（推荐先做）
specbridge sync --dry-run --verbose

# 实际同步
specbridge sync --verbose
```

### 6. 验证结果

访问 GitHub 仓库查看创建的 Issues：
```
https://github.com/YOUR_USERNAME/specbridge-test/issues
```

## 测试规格

项目包含两个完整的测试规格：

### 1. 用户认证系统
- **路径**：`.kiro/specs/user-authentication/`
- **包含**：5 个需求、14 个任务
- **标签**：auth, security, api

### 2. 支付系统
- **路径**：`.kiro/specs/payment-system/`
- **包含**：5 个需求、15 个任务
- **标签**：payment, transactions, security

## 常用命令

```bash
# 查看同步状态
specbridge status

# 仅同步任务
specbridge sync --scope tasks --verbose

# 仅同步需求
specbridge sync --scope requirements --verbose

# 同步单个规格
specbridge sync --scope single --id task-1 --verbose

# 模拟同步（不实际修改）
specbridge sync --dry-run --verbose
```

## 修改规格并重新同步

### 1. 修改任务状态

编辑 `.kiro/specs/user-authentication/tasks.md`：

```markdown
# 将任务标记为完成
- [ ] 1.1 创建登录端点  →  - [x] 1.1 创建登录端点

# 将任务标记为进行中
- [ ] 1.2 实现密码验证  →  - [-] 1.2 实现密码验证 (@alice)
```

### 2. 重新同步

```bash
specbridge sync --verbose
```

### 3. 验证更新

- GitHub Issues 状态应该更新
- 应该添加同步评论
- 评论中应该显示变更内容

## 故障排除

### 问题：认证失败

```
Authentication failed for GitHub
```

**解决**：
1. 检查 `GITHUB_TOKEN` 是否设置：`echo $GITHUB_TOKEN`
2. 验证令牌是否有效
3. 检查令牌是否有 `repo` 权限

### 问题：仓库不存在

```
Failed to access repository
```

**解决**：
1. 检查 `.specbridge.yaml` 中的 `owner` 和 `repo`
2. 确保仓库已在 GitHub 上创建
3. 确保令牌有访问权限

### 问题：规格文件未找到

```
Failed to parse Kiro spec
```

**解决**：
1. 检查 `.kiro/specs/` 目录是否存在
2. 检查规格文件是否完整（requirements.md、design.md、tasks.md）
3. 检查文件格式是否正确

## 下一步

- 查看 [SETUP.md](./SETUP.md) 了解详细的测试步骤
- 查看 [README.md](./README.md) 了解项目结构
- 查看 [../docs/E2E_TESTING.md](../docs/E2E_TESTING.md) 了解完整的测试指南

## 需要帮助？

- 📖 [完整文档](../docs)
- 🐛 [问题报告](https://github.com/your-org/specbridge/issues)
- 💬 [讨论](https://github.com/your-org/specbridge/discussions)
