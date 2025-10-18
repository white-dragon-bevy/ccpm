---
allowed-tools: Bash, Read, Write, LS, Task
---

# Epic 启动

启动并行代理在共享分支上执行 epic 任务。

## 用法
```
/pm:epic-start <epic_name>
```

## 快速检查

1. **验证 epic 存在：**
   ```bash
   test -f .claude/epics/$ARGUMENTS/epic.md || echo "❌ Epic 未找到。运行：/pm:prd-parse $ARGUMENTS"
   ```

2. **检查 GitHub 同步：**
   在 epic frontmatter 中查找 `github:` 字段。
   如果缺失："❌ Epic 未同步。先运行：/pm:epic-sync $ARGUMENTS"

3. **检查分支：**
   ```bash
   git branch -a | grep "epic/$ARGUMENTS"
   ```

4. **检查未提交的更改：**
   ```bash
   git status --porcelain
   ```
   如果输出不为空："❌ 您有未提交的更改。在启动 epic 前请提交或暂存它们"

## 说明

### 1. 创建或进入分支

遵循 `/rules/branch-operations.md`：

```bash
# 检查未提交的更改
if [ -n "$(git status --porcelain)" ]; then
  echo "❌ 您有未提交的更改。在启动 epic 前请提交或暂存它们。"
  exit 1
fi

# 如果分支不存在，创建它
if ! git branch -a | grep -q "epic/$ARGUMENTS"; then
  git checkout main
  git pull origin main
  git checkout -b epic/$ARGUMENTS
  git push -u origin epic/$ARGUMENTS
  echo "✅ 已创建分支：epic/$ARGUMENTS"
else
  git checkout epic/$ARGUMENTS
  git pull origin epic/$ARGUMENTS
  echo "✅ 使用现有分支：epic/$ARGUMENTS"
fi
```

### 2. 识别就绪的 Issues

读取 `.claude/epics/$ARGUMENTS/` 中的所有任务文件：
- 解析 frontmatter 中的 `status`、`depends_on`、`parallel` 字段
- 如需要检查 GitHub issue 状态
- 构建依赖关系图

对 issues 进行分类：
- **就绪**：无未满足的依赖，未开始
- **阻塞**：有未满足的依赖
- **进行中**：已经在工作
- **完成**：已完成

### 3. 分析就绪的 Issues

对于每个没有分析的就绪 issue：
```bash
# 检查分析
if ! test -f .claude/epics/$ARGUMENTS/{issue}-analysis.md; then
  echo "正在分析 issue #{issue}..."
  # 运行分析（内联或通过 Task 工具）
fi
```

### 4. 启动并行代理

对于每个有分析的就绪 issue：

```markdown
## 启动 Issue #{issue}：{title}

正在读取分析...
找到 {count} 个并行流：
  - 流 A：{description} (代理-{id})
  - 流 B：{description} (代理-{id})

在分支中启动代理：epic/$ARGUMENTS
```

使用 Task 工具启动每个流：
```yaml
Task:
  description: "Issue #{issue} 流 {X}"
  subagent_type: "{agent_type}"
  prompt: |
    工作分支：epic/$ARGUMENTS
    Issue：#{issue} - {title}
    流：{stream_name}

    您的范围：
    - 文件：{file_patterns}
    - 工作：{stream_description}

    从以下位置读取完整需求：
    - .claude/epics/$ARGUMENTS/{task_file}
    - .claude/epics/$ARGUMENTS/{issue}-analysis.md

    遵循 /rules/agent-coordination.md 中的协调规则

    使用以下消息格式频繁提交：
    "Issue #{issue}: {specific change}"

    在以下位置更新进度：
    .claude/epics/$ARGUMENTS/updates/{issue}/stream-{X}.md
```

### 5. 跟踪活跃代理

创建/更新 `.claude/epics/$ARGUMENTS/execution-status.md`：

```markdown
---
started: {datetime}
branch: epic/$ARGUMENTS
---

# 执行状态

## 活跃代理
- 代理-1：Issue #1234 流 A（数据库）- 启动于 {time}
- 代理-2：Issue #1234 流 B（API）- 启动于 {time}
- 代理-3：Issue #1235 流 A（UI）- 启动于 {time}

## 排队的 Issues
- Issue #1236 - 等待 #1234
- Issue #1237 - 等待 #1235

## 已完成
- {暂无}
```

### 6. 监控和协调

设置监控：
```bash
echo "
代理启动成功！

监控进度：
  /pm:epic-status $ARGUMENTS

查看分支更改：
  git status

停止所有代理：
  /pm:epic-stop $ARGUMENTS

完成后合并：
  /pm:epic-merge $ARGUMENTS
"
```

### 7. 处理依赖关系

当代理完成流时：
- 检查是否有任何被阻塞的 issues 现在就绪
- 为新就绪的工作启动新代理
- 更新 execution-status.md

## 输出格式

```
🚀 Epic 执行已启动：$ARGUMENTS

分支：epic/$ARGUMENTS

在 {issue_count} 个 issues 上启动 {total} 个代理：

Issue #1234：数据库架构
  ├─ 流 A：架构创建（代理-1）✓ 已启动
  └─ 流 B：迁移（代理-2）✓ 已启动

Issue #1235：API 端点
  ├─ 流 A：用户端点（代理-3）✓ 已启动
  ├─ 流 B：帖子端点（代理-4）✓ 已启动
  └─ 流 C：测试（代理-5）⏸ 等待 A 和 B

阻塞的 Issues（2）：
  - #1236：UI 组件（依赖 #1234）
  - #1237：集成（依赖 #1235、#1236）

监控命令：/pm:epic-status $ARGUMENTS
```

## 错误处理

如果代理启动失败：
```
❌ 无法启动代理-{id}
  Issue：#{issue}
  流：{stream}
  错误：{reason}

继续其他代理吗？(yes/no)
```

如果发现未提交的更改：
```
❌ 您有未提交的更改。在启动 epic 前请提交或暂存它们。

提交更改：
  git add .
  git commit -m "您的提交消息"

暂存更改：
  git stash push -m "进行中的工作"
  # (稍后用以下命令恢复：git stash pop)
```

如果分支创建失败：
```
❌ 无法创建分支
  {git 错误消息}

尝试：git branch -d epic/$ARGUMENTS
或：使用以下命令检查现有分支：git branch -a
```

## 重要注意事项

- 遵循 `/rules/branch-operations.md` 进行 git 操作
- 遵循 `/rules/agent-coordination.md` 进行并行工作
- 代理在同一分支工作（不是单独的分支）
- 最大并行代理数应合理（例如 5-10）
- 如启动多个代理，监控系统资源
