---
allowed-tools: Bash, Read, Write, LS, Task
---

# Issue 启动

基于工作流分析，使用并行代理开始处理 GitHub issue。

## 用法
```
/pm:issue-start <issue_number>
```

## 快速检查

1. **获取 issue 详情：**
   ```bash
   gh issue view $ARGUMENTS --json state,title,labels,body
   ```
   如果失败："❌ 无法访问 issue #$ARGUMENTS。检查编号或运行：gh auth login"

2. **查找本地任务文件：**
   - 首先检查 `.claude/epics/*/$ARGUMENTS.md` 是否存在（新命名）
   - 如果未找到，在 frontmatter 中搜索包含 `github:.*issues/$ARGUMENTS` 的文件（旧命名）
   - 如果未找到："❌ issue #$ARGUMENTS 没有本地任务。此 issue 可能是在 PM 系统之外创建的。"

3. **检查分析：**
   ```bash
   test -f .claude/epics/*/$ARGUMENTS-analysis.md || echo "❌ 未找到 issue #$ARGUMENTS 的分析

   运行：/pm:issue-analyze $ARGUMENTS 先
   或：/pm:issue-start $ARGUMENTS --analyze 同时执行两者"
   ```
   如果不存在分析且没有 --analyze 标志，停止执行。

## 说明

### 1. 确保工作树存在

检查 epic 工作树是否存在：
```bash
# 从任务文件查找 epic 名称
epic_name={extracted_from_path}

# 检查工作树
if ! git worktree list | grep -q "epic-$epic_name"; then
  echo "❌ Epic 没有工作树。运行：/pm:epic-start $epic_name"
  exit 1
fi
```

### 2. 读取分析

读取 `.claude/epics/{epic_name}/$ARGUMENTS-analysis.md`：
- 解析并行流
- 识别哪些可以立即开始
- 注意流之间的依赖关系

### 3. 设置进度跟踪

获取当前日期时间：`date -u +"%Y-%m-%dT%H:%M:%SZ"`

创建工作区结构：
```bash
mkdir -p .claude/epics/{epic_name}/updates/$ARGUMENTS
```

使用当前日期时间更新任务文件 frontmatter 的 `updated` 字段。

### 4. 启动并行代理

对于每个可以立即开始的流：

创建 `.claude/epics/{epic_name}/updates/$ARGUMENTS/stream-{X}.md`：
```markdown
---
issue: $ARGUMENTS
stream: {stream_name}
agent: {agent_type}
started: {current_datetime}
status: in_progress
---

# 流 {X}：{stream_name}

## 范围
{stream_description}

## 文件
{file_patterns}

## 进度
- 开始实现
```

使用 Task 工具启动代理：
```yaml
Task:
  description: "Issue #$ARGUMENTS 流 {X}"
  subagent_type: "{agent_type}"
  prompt: |
    您正在 epic 工作树中处理 Issue #$ARGUMENTS。

    工作树位置：../epic-{epic_name}/
    您的流：{stream_name}

    您的范围：
    - 要修改的文件：{file_patterns}
    - 要完成的工作：{stream_description}

    需求：
    1. 从以下位置读取完整任务：.claude/epics/{epic_name}/{task_file}
    2. 仅在您分配的文件中工作
    3. 使用以下格式频繁提交："Issue #$ARGUMENTS: {specific change}"
    4. 在以下位置更新进度：.claude/epics/{epic_name}/updates/$ARGUMENTS/stream-{X}.md
    5. 遵循 /rules/agent-coordination.md 中的协调规则

    如果需要修改范围外的文件：
    - 检查是否有其他流拥有它们
    - 必要时等待
    - 在进度文件中更新协调说明

    完成流的工作后，标记为已完成。
```

### 5. GitHub 分配

```bash
# 分配给自己并标记为进行中
gh issue edit $ARGUMENTS --add-assignee @me --add-label "in-progress"
```

### 6. 输出

```
✅ 已开始 issue #$ARGUMENTS 的并行工作

Epic：{epic_name}
工作树：../epic-{epic_name}/

启动 {count} 个并行代理：
  流 A：{name}（代理-1）✓ 已启动
  流 B：{name}（代理-2）✓ 已启动
  流 C：{name} - 等待（依赖于 A）

进度跟踪：
  .claude/epics/{epic_name}/updates/$ARGUMENTS/

监控命令：/pm:epic-status {epic_name}
同步更新：/pm:issue-sync $ARGUMENTS
```

## 错误处理

如果任何步骤失败，清楚地报告：
- "❌ {什么失败了}：{如何修复}"
- 继续可能的事情
- 永不留下部分状态

## 重要注意事项

遵循 `/rules/datetime.md` 处理时间戳。
保持简单 - 相信 GitHub 和文件系统能正常工作。
