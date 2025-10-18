# 代理协调

在同一 epic worktree 内多个代理并行工作的规则。

## 并行执行原则

1. **文件级并行性** - 处理不同文件的代理永远不会冲突
2. **显式协调** - 当需要同一文件时，明确协调
3. **快速失败** - 立即暴露冲突，不要试图耍聪明
4. **人工解决** - 冲突由人类解决，而非代理

## 工作流分配

每个代理被分配来自 issue 分析的一个工作流：
```yaml
# 来自 {issue}-analysis.md
Stream A: Database Layer
  Files: src/db/*, migrations/*
  Agent: backend-specialist

Stream B: API Layer
  Files: src/api/*
  Agent: api-specialist
```

代理只应修改其分配模式中的文件。

## 文件访问协调

### 修改前检查
修改共享文件前：
```bash
# 检查文件是否正在被修改
git status {file}

# 如果被另一个代理修改，等待
if [[ $(git status --porcelain {file}) ]]; then
  echo "Waiting for {file} to be available..."
  sleep 30
  # 重试
fi
```

### 原子提交
使提交原子化和专注：
```bash
# 好 - 单一目的提交
git add src/api/users.ts src/api/users.test.ts
git commit -m "Issue #1234: Add user CRUD endpoints"

# 坏 - 混合关注点
git add src/api/* src/db/* src/ui/*
git commit -m "Issue #1234: Multiple changes"
```

## 代理间通信

### 通过提交
代理通过提交看到彼此的工作：
```bash
# 代理检查其他人做了什么
git log --oneline -10

# 代理拉取最新更改
git pull origin epic/{name}
```

### 通过进度文件
每个流维护进度：
```markdown
# .claude/epics/{epic}/updates/{issue}/stream-A.md
---
stream: Database Layer
agent: backend-specialist
started: {datetime}
status: in_progress
---

## Completed
- Created user table schema
- Added migration files

## Working On
- Adding indexes

## Blocked
- None
```

### 通过分析文件
分析文件是契约：
```yaml
# 代理读取此文件以理解边界
Stream A:
  Files: src/db/*  # Agent A only touches these
Stream B:
  Files: src/api/* # Agent B only touches these
```

## 处理冲突

### 冲突检测
```bash
# 如果提交因冲突失败
git commit -m "Issue #1234: Update"
# Error: conflicts exist

# 代理应报告并等待
echo "❌ Conflict detected in {files}"
echo "Human intervention needed"
```

### 冲突解决
始终交给人类：
1. 代理检测到冲突
2. 代理报告问题
3. 代理暂停工作
4. 人类解决
5. 代理继续

永远不要尝试自动合并解决。

## 同步点

### 自然同步点
- 每次提交后
- 开始新文件前
- 切换工作流时
- 每 30 分钟工作后

### 显式同步
```bash
# 拉取最新更改
git pull --rebase origin epic/{name}

# 如果冲突，停止并报告
if [[ $? -ne 0 ]]; then
  echo "❌ Sync failed - human help needed"
  exit 1
fi
```

## 代理通信协议

### 状态更新
代理应定期更新其状态：
```bash
# 每个重要步骤更新进度文件
echo "✅ Completed: Database schema" >> stream-A.md
git add stream-A.md
git commit -m "Progress: Stream A - schema complete"
```

### 协调请求
当代理需要协调时：
```markdown
# In stream-A.md
## Coordination Needed
- Need to update src/types/index.ts
- Will modify after Stream B commits
- ETA: 10 minutes
```

## 并行提交策略

### 不可能冲突
当处理完全不同的文件时：
```bash
# 这些可以同时发生
Agent-A: git commit -m "Issue #1234: Update database"
Agent-B: git commit -m "Issue #1235: Update UI"
Agent-C: git commit -m "Issue #1236: Add tests"
```

### 需要时顺序执行
当触及共享资源时：
```bash
# Agent A 先提交
git add src/types/index.ts
git commit -m "Issue #1234: Update type definitions"

# Agent B 等待，然后继续
# (在 A 提交后)
git pull
git add src/api/users.ts
git commit -m "Issue #1235: Use new types"
```

## 最佳实践

1. **早提交、频繁提交** - 更小的提交 = 更少的冲突
2. **保持在自己的车道** - 只修改分配的文件
3. **传达变更** - 更新进度文件
4. **频繁拉取** - 与其他代理保持同步
5. **大声失败** - 立即报告问题
6. **永不强制** - 永远不使用 `--force` 标志

## 常见模式

### 开始工作
```bash
1. cd ../epic-{name}
2. git pull
3. Check {issue}-analysis.md for assignment
4. Update stream-{X}.md with "started"
5. Begin work on assigned files
```

### 工作期间
```bash
1. Make changes to assigned files
2. Commit with clear message
3. Update progress file
4. Check for new commits from others
5. Continue or coordinate as needed
```

### 完成工作
```bash
1. Final commit for stream
2. Update stream-{X}.md with "completed"
3. Check if other streams need help
4. Report completion
```
