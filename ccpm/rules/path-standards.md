# 路径标准规范

## 概述
本规范定义了 Claude Code PM 系统内文件路径使用标准，以确保文档可移植性、隐私保护和一致性。

## 核心原则

### 1. 隐私保护
- **禁止**包含用户名的绝对路径
- **禁止**在公共文档中暴露本地目录结构
- **禁止**在 GitHub Issue 评论中包含完整的本地路径

### 2. 可移植性原则
- **优先**使用相对路径引用项目文件
- **确保**文档在不同开发环境中工作
- **避免**特定于环境的路径格式

## 路径格式标准

### 项目文件引用 ✅
```markdown
# 正确示例
- `internal/auth/server.go`
- `cmd/server/main.go`
- `.claude/commands/pm/sync.md`

# 错误示例 ❌
- `/Users/username/project/internal/auth/server.go`
- `C:\Users\username\project\cmd\server\main.go`
```

### 跨项目/Worktree 引用 ✅
```markdown
# 正确示例
- `../project-name/internal/auth/server.go`
- `../worktree-name/src/components/Button.tsx`

# 错误示例 ❌
- `/Users/username/parent-dir/project-name/internal/auth/server.go`
- `/home/user/projects/worktree-name/src/components/Button.tsx`
```

### 代码注释文件引用 ✅
```go
// 正确示例
// See internal/processor/converter.go for data transformation
// Configuration loaded from configs/production.yml

// 错误示例 ❌
// See /Users/username/parent-dir/project-name/internal/processor/converter.go
```

## 实施规则

### 文档生成规则
1. **Issue sync 模板**：使用相对路径模板变量
2. **进度报告**：自动将绝对路径转换为相对路径
3. **技术文档**：一致地使用项目根相对路径

### 路径变量标准
```yaml
# 模板变量定义
project_root: "."              # 当前项目根目录
worktree_path: "../{name}"     # Worktree 相对路径
internal_path: "internal/"     # 内部模块目录
config_path: "configs/"        # 配置文件目录
```

### 自动清理规则
```bash
# 路径规范化函数
normalize_paths() {
  local content="$1"
  # 删除用户特定路径（通用模式）
  content=$(echo "$content" | sed "s|/Users/[^/]*/[^/]*/|../|g")
  content=$(echo "$content" | sed "s|/home/[^/]*/[^/]*/|../|g")
  content=$(echo "$content" | sed "s|C:\\\\Users\\\\[^\\\\]*\\\\[^\\\\]*\\\\|..\\\\|g")
  echo "$content"
}
```

## PM 命令集成

### issue-sync 命令更新
- 同步前自动清理路径格式
- 使用相对路径模板生成评论
- 使用标准化路径记录交付物

### epic-sync 命令更新
- 标准化任务文件路径
- 清理 GitHub issue 正文路径
- 在映射文件中使用相对路径

## 验证检查

### 自动检查脚本
```bash
# 检查绝对路径违规
check_absolute_paths() {
  echo "Checking for absolute path violations..."
  rg -n "/Users/|/home/|C:\\\\\\\\" .claude/ || echo "✅ No absolute paths found"
}

# 检查 GitHub 同步内容
check_sync_content() {
  echo "Checking sync content path formats..."
  # 实现具体检查逻辑
}
```

### 手动审查清单
- [ ] GitHub Issue 评论不包含绝对路径
- [ ] 本地文档一致地使用相对路径
- [ ] 代码注释路径遵循标准
- [ ] 配置文件路径已标准化

## 错误处理

### 发现绝对路径时
1. **立即行动**：清理已发布的公共内容
2. **批量修复**：更新本地文档格式
3. **预防**：更新生成模板

### 紧急程序
如果隐私信息已泄露：
1. 立即编辑 GitHub Issues/评论
2. 如有必要清理 Git 历史
3. 更新相关文档和模板
4. 建立监控以防止再次发生

## 示例对比

### 文档前后
```markdown
# 之前 ❌
- ✅ Implemented `/Users/username/parent-dir/project-name/internal/auth/server.go` core logic

# 之后 ✅
- ✅ Implemented `../project-name/internal/auth/server.go` core logic
```

### GitHub 评论格式
```markdown
# 正确格式 ✅
## 📦 Deliverables
- `internal/formatter/batch.go` - Batch formatter
- `internal/processor/sorter.go` - Sorting algorithm
- `cmd/server/main.go` - Server entry point

# 错误格式 ❌
## 📦 Deliverables
- `/Users/username/parent-dir/project-name/internal/formatter/batch.go`
```

本规范确保项目文档保持专业性、可移植性和隐私安全。
