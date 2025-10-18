---
allowed-tools: Bash, Read, Write, LS, Task
---

# Epic 同步

将 epic 和任务推送到 GitHub 作为 issues。

## 用法
```
/pm:epic-sync <feature_name>
```

## 快速检查

```bash
# 验证 epic 存在
test -f .claude/epics/$ARGUMENTS/epic.md || echo "❌ Epic 未找到。运行：/pm:prd-parse $ARGUMENTS"

# 统计任务文件
ls .claude/epics/$ARGUMENTS/*.md 2>/dev/null | grep -v epic.md | wc -l
```

如果未找到任务："❌ 没有要同步的任务。运行：/pm:epic-decompose $ARGUMENTS"

## 说明

### 0. 检查远程仓库

遵循 `/rules/github-operations.md` 确保我们不会同步到 CCPM 模板：

```bash
# 检查远程 origin 是否是 CCPM 模板仓库
remote_url=$(git remote get-url origin 2>/dev/null || echo "")
if [[ "$remote_url" == *"automazeio/ccpm"* ]] || [[ "$remote_url" == *"automazeio/ccpm.git"* ]]; then
  echo "❌ 错误：您正在尝试与 CCPM 模板仓库同步！"
  echo ""
  echo "此仓库（automazeio/ccpm）是供他人使用的模板。"
  echo "您不应该在这里创建 issues 或 PR。"
  echo ""
  echo "修复方法："
  echo "1. 将此仓库 fork 到您自己的 GitHub 账户"
  echo "2. 更新您的远程 origin："
  echo "   git remote set-url origin https://github.com/YOUR_USERNAME/YOUR_REPO.git"
  echo ""
  echo "或者如果这是一个新项目："
  echo "1. 在 GitHub 上创建一个新仓库"
  echo "2. 更新您的远程 origin："
  echo "   git remote set-url origin https://github.com/YOUR_USERNAME/YOUR_REPO.git"
  echo ""
  echo "当前远程：$remote_url"
  exit 1
fi
```

### 1. 创建 Epic Issue

#### 首先，检测 GitHub 仓库：
```bash
# 从 git remote 获取当前仓库
remote_url=$(git remote get-url origin 2>/dev/null || echo "")
REPO=$(echo "$remote_url" | sed 's|.*github.com[:/]||' | sed 's|\.git$||')
[ -z "$REPO" ] && REPO="user/repo"
echo "在仓库中创建 issues：$REPO"
```

剥离 frontmatter 并准备 GitHub issue 正文：
```bash
# 提取不含 frontmatter 的内容
sed '1,/^---$/d; 1,/^---$/d' .claude/epics/$ARGUMENTS/epic.md > /tmp/epic-body-raw.md

# 移除 "## Tasks Created" 部分并用 Stats 替换
awk '
  /^## Tasks Created/ {
    in_tasks=1
    next
  }
  /^## / && in_tasks {
    in_tasks=0
    # 当我们遇到 Tasks Created 之后的下一个部分时，添加 Stats
    if (total_tasks) {
      print "## Stats"
      print ""
      print "Total tasks: " total_tasks
      print "Parallel tasks: " parallel_tasks " (can be worked on simultaneously)"
      print "Sequential tasks: " sequential_tasks " (have dependencies)"
      if (total_effort) print "Estimated total effort: " total_effort " hours"
      print ""
    }
  }
  /^Total tasks:/ && in_tasks { total_tasks = $3; next }
  /^Parallel tasks:/ && in_tasks { parallel_tasks = $3; next }
  /^Sequential tasks:/ && in_tasks { sequential_tasks = $3; next }
  /^Estimated total effort:/ && in_tasks {
    gsub(/^Estimated total effort: /, "")
    total_effort = $0
    next
  }
  !in_tasks { print }
  END {
    # 如果在 EOF 时仍在 tasks 部分，添加 stats
    if (in_tasks && total_tasks) {
      print "## Stats"
      print ""
      print "Total tasks: " total_tasks
      print "Parallel tasks: " parallel_tasks " (can be worked on simultaneously)"
      print "Sequential tasks: " sequential_tasks " (have dependencies)"
      if (total_effort) print "Estimated total effort: " total_effort
    }
  }
' /tmp/epic-body-raw.md > /tmp/epic-body.md

# 从内容确定 epic 类型（功能 vs bug）
if grep -qi "bug\|fix\|issue\|problem\|error" /tmp/epic-body.md; then
  epic_type="bug"
else
  epic_type="feature"
fi

# 使用标签创建 epic issue
epic_number=$(gh issue create \
  --repo "$REPO" \
  --title "Epic: $ARGUMENTS" \
  --body-file /tmp/epic-body.md \
  --label "epic,epic:$ARGUMENTS,$epic_type" \
  --json number -q .number)
```

存储返回的 issue 编号以更新 epic frontmatter。

### 2. 创建任务子 Issues

检查 gh-sub-issue 是否可用：
```bash
if gh extension list | grep -q "yahsan2/gh-sub-issue"; then
  use_subissues=true
else
  use_subissues=false
  echo "⚠️ gh-sub-issue 未安装。使用回退模式。"
fi
```

统计任务文件以确定策略：
```bash
task_count=$(ls .claude/epics/$ARGUMENTS/[0-9][0-9][0-9].md 2>/dev/null | wc -l)
```

### 小批量（< 5 个任务）：顺序创建

```bash
if [ "$task_count" -lt 5 ]; then
  # 小批量顺序创建
  for task_file in .claude/epics/$ARGUMENTS/[0-9][0-9][0-9].md; do
    [ -f "$task_file" ] || continue

    # 从 frontmatter 提取任务名称
    task_name=$(grep '^name:' "$task_file" | sed 's/^name: *//')

    # 从任务内容剥离 frontmatter
    sed '1,/^---$/d; 1,/^---$/d' "$task_file" > /tmp/task-body.md

    # 使用标签创建子 issue
    if [ "$use_subissues" = true ]; then
      task_number=$(gh sub-issue create \
        --parent "$epic_number" \
        --title "$task_name" \
        --body-file /tmp/task-body.md \
        --label "task,epic:$ARGUMENTS" \
        --json number -q .number)
    else
      task_number=$(gh issue create \
        --repo "$REPO" \
        --title "$task_name" \
        --body-file /tmp/task-body.md \
        --label "task,epic:$ARGUMENTS" \
        --json number -q .number)
    fi

    # 记录映射以便重命名
    echo "$task_file:$task_number" >> /tmp/task-mapping.txt
  done

  # 创建所有 issues 后，更新引用并重命名文件
  # 这遵循下面步骤 3 的相同过程
fi
```

### 较大批量：并行创建

```bash
if [ "$task_count" -ge 5 ]; then
  echo "并行创建 $task_count 个子 issues..."

  # 检查 gh-sub-issue 是否可用于并行代理
  if gh extension list | grep -q "yahsan2/gh-sub-issue"; then
    subissue_cmd="gh sub-issue create --parent $epic_number"
  else
    subissue_cmd="gh issue create --repo \"$REPO\""
  fi

  # 批量处理任务以并行处理
  # 生成代理以并行创建子 issues，使用正确的标签
  # 每个代理必须使用：--label "task,epic:$ARGUMENTS"
fi
```

使用 Task 工具进行并行创建：
```yaml
Task:
  description: "创建 GitHub 子 issues 批次 {X}"
  subagent_type: "general-purpose"
  prompt: |
    为 epic $ARGUMENTS 创建 GitHub 子 issues
    父 epic issue：#$epic_number

    要处理的任务：
    - {3-4 个任务文件列表}

    对于每个任务文件：
    1. 从 frontmatter 提取任务名称
    2. 使用以下命令剥离 frontmatter：sed '1,/^---$/d; 1,/^---$/d'
    3. 使用以下命令创建子 issue：
       - 如果 gh-sub-issue 可用：
         gh sub-issue create --parent $epic_number --title "$task_name" \
           --body-file /tmp/task-body.md --label "task,epic:$ARGUMENTS"
       - 否则：
         gh issue create --repo "$REPO" --title "$task_name" --body-file /tmp/task-body.md \
           --label "task,epic:$ARGUMENTS"
    4. 记录：task_file:issue_number

    重要：始终包含带有 "task,epic:$ARGUMENTS" 的 --label 参数

    返回文件到 issue 编号的映射。
```

从并行代理整合结果：
```bash
# 从代理收集所有映射
cat /tmp/batch-*/mapping.txt >> /tmp/task-mapping.txt

# 重要：整合后，遵循步骤 3 以：
# 1. 构建旧->新 ID 映射
# 2. 更新所有任务引用（depends_on、conflicts_with）
# 3. 使用适当的 frontmatter 更新重命名文件
```

### 3. 重命名任务文件并更新引用

首先，构建旧编号到新 issue ID 的映射：
```bash
# 创建从旧任务编号（001、002 等）到新 issue ID 的映射
> /tmp/id-mapping.txt
while IFS=: read -r task_file task_number; do
  # 从文件名提取旧编号（例如，从 001.md 提取 001）
  old_num=$(basename "$task_file" .md)
  echo "$old_num:$task_number" >> /tmp/id-mapping.txt
done < /tmp/task-mapping.txt
```

然后重命名文件并更新所有引用：
```bash
# 处理每个任务文件
while IFS=: read -r task_file task_number; do
  new_name="$(dirname "$task_file")/${task_number}.md"

  # 读取文件内容
  content=$(cat "$task_file")

  # 更新 depends_on 和 conflicts_with 引用
  while IFS=: read -r old_num new_num; do
    # 更新像 [001, 002] 这样的数组以使用新 issue 编号
    content=$(echo "$content" | sed "s/\b$old_num\b/$new_num/g")
  done < /tmp/id-mapping.txt

  # 将更新的内容写入新文件
  echo "$content" > "$new_name"

  # 如果与新文件不同，删除旧文件
  [ "$task_file" != "$new_name" ] && rm "$task_file"

  # 更新 frontmatter 中的 github 字段
  # 将 GitHub URL 添加到 frontmatter
  repo=$(gh repo view --json nameWithOwner -q .nameWithOwner)
  github_url="https://github.com/$repo/issues/$task_number"

  # 使用 GitHub URL 和当前时间戳更新 frontmatter
  current_date=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

  # 使用 sed 更新 github 和 updated 字段
  sed -i.bak "/^github:/c\github: $github_url" "$new_name"
  sed -i.bak "/^updated:/c\updated: $current_date" "$new_name"
  rm "${new_name}.bak"
done < /tmp/task-mapping.txt
```

### 4. 更新 Epic 任务列表（仅回退）

如果不使用 gh-sub-issue，将任务列表添加到 epic：

```bash
if [ "$use_subissues" = false ]; then
  # 获取当前 epic 正文
  gh issue view ${epic_number} --json body -q .body > /tmp/epic-body.md

  # 追加任务列表
  cat >> /tmp/epic-body.md << 'EOF'

  ## Tasks
  - [ ] #${task1_number} ${task1_name}
  - [ ] #${task2_number} ${task2_name}
  - [ ] #${task3_number} ${task3_name}
  EOF

  # 更新 epic issue
  gh issue edit ${epic_number} --body-file /tmp/epic-body.md
fi
```

使用 gh-sub-issue，这是自动的！

### 5. 更新 Epic 文件

使用 GitHub URL、时间戳和真实任务 ID 更新 epic 文件：

#### 5a. 更新 Frontmatter
```bash
# 获取仓库信息
repo=$(gh repo view --json nameWithOwner -q .nameWithOwner)
epic_url="https://github.com/$repo/issues/$epic_number"
current_date=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

# 更新 epic frontmatter
sed -i.bak "/^github:/c\github: $epic_url" .claude/epics/$ARGUMENTS/epic.md
sed -i.bak "/^updated:/c\updated: $current_date" .claude/epics/$ARGUMENTS/epic.md
rm .claude/epics/$ARGUMENTS/epic.md.bak
```

#### 5b. 更新 Tasks Created 部分
```bash
# 创建一个包含更新的 Tasks Created 部分的临时文件
cat > /tmp/tasks-section.md << 'EOF'
## Tasks Created
EOF

# 添加每个任务及其真实 issue 编号
for task_file in .claude/epics/$ARGUMENTS/[0-9]*.md; do
  [ -f "$task_file" ] || continue

  # 获取 issue 编号（不含 .md 的文件名）
  issue_num=$(basename "$task_file" .md)

  # 从 frontmatter 获取任务名称
  task_name=$(grep '^name:' "$task_file" | sed 's/^name: *//')

  # 获取并行状态
  parallel=$(grep '^parallel:' "$task_file" | sed 's/^parallel: *//')

  # 添加到 tasks 部分
  echo "- [ ] #${issue_num} - ${task_name} (parallel: ${parallel})" >> /tmp/tasks-section.md
done

# 添加摘要统计
total_count=$(ls .claude/epics/$ARGUMENTS/[0-9]*.md 2>/dev/null | wc -l)
parallel_count=$(grep -l '^parallel: true' .claude/epics/$ARGUMENTS/[0-9]*.md 2>/dev/null | wc -l)
sequential_count=$((total_count - parallel_count))

cat >> /tmp/tasks-section.md << EOF

Total tasks: ${total_count}
Parallel tasks: ${parallel_count}
Sequential tasks: ${sequential_count}
EOF

# 替换 epic.md 中的 Tasks Created 部分
# 首先，创建备份
cp .claude/epics/$ARGUMENTS/epic.md .claude/epics/$ARGUMENTS/epic.md.backup

# 使用 awk 替换部分
awk '
  /^## Tasks Created/ {
    skip=1
    while ((getline line < "/tmp/tasks-section.md") > 0) print line
    close("/tmp/tasks-section.md")
  }
  /^## / && !/^## Tasks Created/ { skip=0 }
  !skip && !/^## Tasks Created/ { print }
' .claude/epics/$ARGUMENTS/epic.md.backup > .claude/epics/$ARGUMENTS/epic.md

# 清理
rm .claude/epics/$ARGUMENTS/epic.md.backup
rm /tmp/tasks-section.md
```

### 6. 创建映射文件

创建 `.claude/epics/$ARGUMENTS/github-mapping.md`：
```bash
# 创建映射文件
cat > .claude/epics/$ARGUMENTS/github-mapping.md << EOF
# GitHub Issue 映射

Epic：#${epic_number} - https://github.com/${repo}/issues/${epic_number}

Tasks:
EOF

# 添加每个任务映射
for task_file in .claude/epics/$ARGUMENTS/[0-9]*.md; do
  [ -f "$task_file" ] || continue

  issue_num=$(basename "$task_file" .md)
  task_name=$(grep '^name:' "$task_file" | sed 's/^name: *//')

  echo "- #${issue_num}: ${task_name} - https://github.com/${repo}/issues/${issue_num}" >> .claude/epics/$ARGUMENTS/github-mapping.md
done

# 添加同步时间戳
echo "" >> .claude/epics/$ARGUMENTS/github-mapping.md
echo "Synced: $(date -u +"%Y-%m-%dT%H:%M:%SZ")" >> .claude/epics/$ARGUMENTS/github-mapping.md
```

### 7. 创建工作树

遵循 `/rules/worktree-operations.md` 创建开发工作树：

```bash
# 确保 main 是最新的
git checkout main
git pull origin main

# 为 epic 创建工作树
git worktree add ../epic-$ARGUMENTS -b epic/$ARGUMENTS

echo "✅ 已创建工作树：../epic-$ARGUMENTS"
```

### 8. 输出

```
✅ 已同步到 GitHub
  - Epic：#{epic_number} - {epic_title}
  - Tasks：已创建 {count} 个子 issues
  - 标签已应用：epic、task、epic:{name}
  - 文件已重命名：001.md → {issue_id}.md
  - 引用已更新：depends_on/conflicts_with 现在使用 issue ID
  - 工作树：../epic-$ARGUMENTS

下一步：
  - 开始并行执行：/pm:epic-start $ARGUMENTS
  - 或处理单个 issue：/pm:issue-start {issue_number}
  - 查看 epic：https://github.com/{owner}/{repo}/issues/{epic_number}
```

## 错误处理

遵循 `/rules/github-operations.md` 处理 GitHub CLI 错误。

如果任何 issue 创建失败：
- 报告成功的内容
- 注明失败的内容
- 不尝试回滚（部分同步是可以的）

## 重要注意事项

- 信任 GitHub CLI 身份验证
- 不预先检查重复项
- 仅在成功创建后更新 frontmatter
- 保持操作简单和原子化
