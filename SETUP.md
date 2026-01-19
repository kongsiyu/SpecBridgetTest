# SpecBridge E2E 测试设置指南

本文档提供了详细的 E2E 测试设置和执行步骤。

## 前置条件

1. **SpecBridge 已安装**
   ```bash
   npm install -g specbridge
   # 或者使用本地版本
   npm run dev -- sync
   ```

2. **GitHub 账户和个人访问令牌**
   - 访问 https://github.com/settings/tokens
   - 创建新令牌，选择 `repo` 权限

3. **测试仓库**
   - 在 GitHub 上创建一个新的公开仓库（例如 `specbridge-test`）
   - 记下 owner 和 repo 名称

## 步骤 1：环境准备

### 1.1 设置环境变量

```bash
# Windows (PowerShell)
$env:GITHUB_TOKEN = "your-token-here"

# Windows (CMD)
set GITHUB_TOKEN=your-token-here

# Linux/macOS
export GITHUB_TOKEN="your-token-here"
```

### 1.2 验证 SpecBridge 安装

```bash
specbridge --version
```

## 步骤 2：初始化配置

### 2.1 进入项目目录

```bash
cd SpecBridgeTest
```

### 2.2 初始化配置

```bash
specbridge init
```

这会创建 `.specbridge.yaml` 文件。

### 2.3 编辑配置文件

编辑 `.specbridge.yaml`：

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

**重要**：将 `your-github-username` 替换为你的 GitHub 用户名。

## 步骤 3：验证规格文件

### 3.1 检查规格文件

```bash
# 查看规格文件结构
ls -la .kiro/specs/

# 查看用户认证规格
cat .kiro/specs/user-authentication/requirements.md
cat .kiro/specs/user-authentication/design.md
cat .kiro/specs/user-authentication/tasks.md
```

### 3.2 验证文件内容

确保每个规格目录都包含：
- `requirements.md` - 需求文档
- `design.md` - 设计文档
- `tasks.md` - 任务列表

## 步骤 4：执行首次同步

### 4.1 模拟同步（推荐先做）

```bash
specbridge sync --dry-run
```

**预期输出**：
- 显示将要创建的 Issues 数量
- 不实际修改任何内容

### 4.2 实际同步

```bash
specbridge sync --verbose
```

**预期输出**：
- 显示同步进度
- 创建新的 GitHub Issues
- 显示创建的 Issue 数量
- 生成 `.specbridge/sync-state.json` 文件

### 4.3 查看同步状态

```bash
specbridge status
```

**预期输出**：
- 上次同步时间
- 同步状态
- 已同步项目数

## 步骤 5：验证 GitHub Issues

### 5.1 访问 GitHub 仓库

打开浏览器访问：`https://github.com/your-username/specbridge-test/issues`

### 5.2 验证 Issues 创建

检查以下内容：

- ✅ **Issues 数量**：应该有多个 Issues（来自两个规格）
- ✅ **Issue 标题**：应该显示任务标题
- ✅ **Issue 描述**：应该包含任务详情
- ✅ **Issue 标签**：应该包含 `specbridge:task-id:*` 标签
- ✅ **Issue 状态**：
  - 打开状态：todo、in_progress 的任务
  - 关闭状态：done 的任务

### 5.3 检查 Issue 详情

点击一个 Issue，验证：
- 标题正确
- 描述包含任务信息
- 标签正确
- 状态正确

## 步骤 6：修改规格文档

### 6.1 编辑任务文件

编辑 `.kiro/specs/user-authentication/tasks.md`：

```markdown
# 修改前
- [ ] 1.1 创建登录 API

# 修改后
- [x] 1.1 创建登录 API  # 标记为完成

# 修改任务标题
- [ ] 1.2 实现注册功能 → - [ ] 1.2 实现高级注册功能
```

### 6.2 修改需求文件

编辑 `.kiro/specs/user-authentication/requirements.md`：

```markdown
# 添加新需求或修改现有需求
```

## 步骤 7：执行第二次同步

### 7.1 模拟同步

```bash
specbridge sync --dry-run --verbose
```

### 7.2 实际同步

```bash
specbridge sync --verbose
```

**预期输出**：
- 显示更新的 Issues
- 显示更新数量
- 不创建新的 Issues（因为已存在）

## 步骤 8：验证 GitHub Issues 更新

### 8.1 刷新 GitHub Issues 页面

### 8.2 验证更新

检查以下内容：
- ✅ Issue 标题已更新
- ✅ Issue 状态已更新（完成的任务应该关闭）
- ✅ Issue 评论中显示了同步时间戳
- ✅ 评论中列出了变更内容

## 步骤 9：测试同步粒度

### 9.1 仅同步任务

```bash
specbridge sync --scope tasks --verbose
```

### 9.2 仅同步需求

```bash
specbridge sync --scope requirements --verbose
```

### 9.3 同步单个项目

```bash
specbridge sync --scope single --id task-1 --verbose
```

### 9.4 模拟同步

```bash
specbridge sync --dry-run --verbose
```

## 步骤 10：验证同步状态持久化

### 10.1 查看同步状态文件

```bash
# Windows
type .specbridge\sync-state.json

# Linux/macOS
cat .specbridge/sync-state.json
```

**预期内容**：
```json
{
  "task-1": 123,
  "task-2": 124,
  "req-1": 125,
  ...
}
```

### 10.2 验证映射关系

- 每个规格 ID 都应该映射到一个 GitHub Issue 号
- Issue 号应该是有效的（可以在 GitHub 上访问）

## 测试检查清单

完成所有步骤后，检查以下项目：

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

### 问题：认证失败

**症状**：`Authentication failed for GitHub`

**解决方案**：
1. 检查 `GITHUB_TOKEN` 环境变量是否设置
2. 验证令牌是否有效（未过期）
3. 验证令牌有 `repo` 权限

### 问题：仓库访问失败

**症状**：`Failed to access repository`

**解决方案**：
1. 检查 `.specbridge.yaml` 中的 `owner` 和 `repo` 是否正确
2. 验证仓库是否存在
3. 验证令牌对该仓库有访问权限

### 问题：规格文件未找到

**症状**：`Failed to parse Kiro spec`

**解决方案**：
1. 检查 `.specbridge.yaml` 中的 `source.path` 是否正确
2. 验证规格文件是否存在
3. 检查文件格式是否正确

### 问题：Issues 未创建

**症状**：同步成功但 GitHub 上没有新 Issues

**解决方案**：
1. 检查 GitHub 仓库的 Issues 选项是否启用
2. 验证令牌权限
3. 查看详细日志：`specbridge sync --verbose`

## 清理测试数据

完成测试后，清理测试数据：

```bash
# 删除本地同步状态
rm -r .specbridge/

# 删除配置文件（可选）
rm .specbridge.yaml

# 在 GitHub 上删除测试 Issues（手动操作）
# 访问仓库 → Issues → 选择所有 → Delete
```

## 相关文档

- [E2E 测试指南](../docs/E2E_TESTING.md)
- [配置参考](../docs/CONFIGURATION.md)
- [CLI 使用指南](../docs/CLI_USAGE.md)
- [故障排除](../docs/E2E_TESTING.md#故障排除)
