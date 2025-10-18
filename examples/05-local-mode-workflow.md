# 场景 5：本地模式工作流

## 📋 场景描述

在没有 GitHub 或不想同步到远程的情况下，完全本地使用 CCPM 进行项目管理。

**适用于**：
- 个人项目或原型
- 不需要团队协作
- 私密项目
- 离线开发

## 🎯 前置条件

- 不需要 GitHub CLI
- 不需要 `gh-sub-issue` 扩展
- 只需要 Git（用于版本控制）

---

## 📖 完整工作流

### 阶段 1：初始化项目

#### 1.1 创建项目目录
```bash
mkdir my-local-project
cd my-local-project
git init
```

#### 1.2 初始化 CCPM（跳过 GitHub）
```bash
/pm:init --local
```

**或手动创建结构**：
```bash
mkdir -p .claude/context
mkdir -p .claude/epics
mkdir -p prds
mkdir -p ccpm/rules
mkdir -p ccpm/commands
```

#### 1.3 创建项目上下文
```bash
/context:create
```

---

### 阶段 2：创建需求和 Epic

#### 2.1 创建 PRD
```bash
/pm:prd-new my-feature
```

**交互和生成 PRD 文件**（与正常模式相同）：
`prds/my-feature.md`

#### 2.2 转换为 Epic
```bash
/pm:prd-parse my-feature
```

**生成**：`epics/my-feature/epic.md`

#### 2.3 分解为任务（不同步）
```bash
# ❌ 不要用 oneshot（会尝试同步 GitHub）
# /pm:epic-oneshot my-feature

# ✅ 只分解，不同步
/pm:epic-decompose my-feature
```

**生成任务文件**：
```
epics/my-feature/
├── epic.md
├── 001.md  # 注意：不是 GitHub Issue 编号
├── 002.md
├── 003.md
└── 004.md
```

**任务文件示例**（`epics/my-feature/001.md`）：
```markdown
---
id: local-001        # 本地 ID
title: 实现数据库 schema
epic: my-feature
status: pending
priority: high
created: 2025-01-15T10:00:00Z
# 注意：没有 github 字段
---

# 任务 001：实现数据库 schema

## 描述
创建用户和任务相关的数据库表结构。

## Acceptance Criteria
- [ ] 创建 users 表
- [ ] 创建 tasks 表
- [ ] 添加索引
- [ ] 编写迁移脚本

## 影响文件
- db/schema.sql
- db/migrations/001_initial.sql
```

---

### 阶段 3：执行任务（本地模式）

#### 3.1 查看任务列表
```bash
/pm:epic-show my-feature
```

**输出**：
```
📊 Epic: my-feature

状态：0/4 任务完成

任务列表：
  ⏳ 001: 实现数据库 schema [pending]
  ⏳ 002: 实现后端 API [pending]
  ⏳ 003: 实现前端 UI [pending]
  ⏳ 004: 添加测试 [pending]

📁 位置：epics/my-feature/

💡 本地模式：任务不会同步到 GitHub
   手动更新任务文件的 status 字段
```

#### 3.2 开始任务（手动模式）

**方式 A：手动工作**
```bash
# 1. 查看任务
cat epics/my-feature/001.md

# 2. 创建分支（可选）
git checkout -b feature/my-feature

# 3. 开始工作
# 实现代码...

# 4. 提交
git add .
git commit -m "feat: implement database schema (task 001)"

# 5. 手动更新任务状态
# 编辑 epics/my-feature/001.md
```

编辑任务文件：
```markdown
---
id: local-001
status: completed    # pending → completed
completed: 2025-01-15T14:30:00Z  # 添加完成时间
---
```

**方式 B：使用代理（半自动）**
```bash
# 在主对话中
# 你：帮我实现 epics/my-feature/001.md 中的任务

# AI 会：
# 1. 读取任务文件
# 2. 实现代码
# 3. 运行测试
# 4. 创建提交
# 5. （不会自动更新任务状态，需要你手动更新）
```

---

### 阶段 4：追踪进度

#### 4.1 查看 Epic 状态
```bash
/pm:epic-show my-feature
```

#### 4.2 手动维护进度文件

创建 `epics/my-feature/PROGRESS.md`：
```markdown
# Epic: my-feature 进度追踪

## 整体进度
- 总任务：4
- 已完成：2
- 进行中：1
- 待处理：1

## 任务状态
- [x] 001: 数据库 schema - 完成于 2025-01-15
- [x] 002: 后端 API - 完成于 2025-01-16
- [ ] 003: 前端 UI - 进行中
- [ ] 004: 测试 - 待处理

## 最近更新
- 2025-01-16: 完成后端 API，开始前端 UI
- 2025-01-15: 完成数据库 schema

## 阻塞因素
- 无

## 下一步
- 完成前端 UI 的用户表单
- 集成后端 API
```

#### 4.3 更新全局 progress.md
```bash
/context:update
```

**或手动编辑**：
```bash
nano .claude/context/progress.md
```

---

### 阶段 5：版本控制

#### 5.1 提交项目文件
```bash
# 提交 PRD 和 Epic
git add prds/ epics/
git commit -m "docs: add my-feature epic and tasks"

# 提交上下文
git add .claude/context/
git commit -m "docs: update project context"

# 不提交临时文件
echo "epics/*/updates/" >> .gitignore
```

#### 5.2 Git 提交规范

本地模式下的提交消息格式：
```bash
# 任务相关
git commit -m "feat: implement feature X (task 001)"
git commit -m "fix: resolve bug in Y (task 003)"

# 文档相关
git commit -m "docs: update epic progress"
git commit -m "docs: add task 005 for Z"
```

---

## 🔄 本地模式的高级用法

### 1. 使用 Git Worktrees（完全本地）

```bash
# 主仓库
cd my-local-project/

# 为 epic 创建 worktree
git worktree add ../my-feature -b epic/my-feature

# 在 worktree 中工作
cd ../my-feature/

# 实现任务...
git add .
git commit -m "feat: implement task 001"

# 合并回主分支
cd ../my-local-project/
git checkout main
git merge epic/my-feature

# 清理 worktree
git worktree remove ../my-feature
```

### 2. 任务优先级排序

手动创建 `epics/my-feature/ROADMAP.md`：
```markdown
# 任务路线图

## 第一阶段（本周）
- [x] 001: 数据库 schema - 完成
- [ ] 002: 后端 API - 进行中

## 第二阶段（下周）
- [ ] 003: 前端 UI
- [ ] 004: 测试

## 第三阶段（下下周）
- [ ] 005: 部署配置
- [ ] 006: 文档
```

### 3. 本地 Issue 编号系统

创建 `epics/my-feature/TASKS.md` 作为索引：
```markdown
# 任务清单

| ID | 文件 | 标题 | 状态 | 优先级 |
|----|------|------|------|--------|
| 001 | 001.md | 数据库 schema | ✅ 完成 | 高 |
| 002 | 002.md | 后端 API | 🚧 进行中 | 高 |
| 003 | 003.md | 前端 UI | ⏳ 待处理 | 中 |
| 004 | 004.md | 测试 | ⏳ 待处理 | 低 |

## 标签说明
- ✅ 完成
- 🚧 进行中
- ⏳ 待处理
- ❌ 取消
- 🔄 重做
```

### 4. 简化的命令脚本

创建 `scripts/local-pm.sh`：
```bash
#!/bin/bash

# 本地模式的快捷命令

case "$1" in
  list)
    echo "=== 任务列表 ==="
    for epic in epics/*/; do
      echo "\n📁 Epic: $(basename $epic)"
      for task in $epic/*.md; do
        if [[ $task != */epic.md ]]; then
          status=$(grep "^status:" $task | cut -d: -f2 | tr -d ' ')
          title=$(grep "^title:" $task | cut -d: -f2-)
          echo "  [$status] $title"
        fi
      done
    done
    ;;

  start)
    task_file="$2"
    echo "开始任务: $task_file"
    sed -i 's/status: pending/status: in_progress/' "$task_file"
    echo "✓ 状态已更新为 in_progress"
    ;;

  done)
    task_file="$2"
    echo "完成任务: $task_file"
    sed -i 's/status: in_progress/status: completed/' "$task_file"
    echo "completed: $(date -u +"%Y-%m-%dT%H:%M:%SZ")" >> "$task_file"
    echo "✓ 状态已更新为 completed"
    ;;

  progress)
    echo "=== 进度概览 ==="
    total=$(find epics -name "*.md" ! -name "epic.md" | wc -l)
    completed=$(grep -l "status: completed" epics/*/*.md | wc -l)
    echo "总任务: $total"
    echo "已完成: $completed"
    echo "完成率: $(($completed * 100 / $total))%"
    ;;

  *)
    echo "用法: $0 {list|start|done|progress} [task_file]"
    ;;
esac
```

使用方式：
```bash
# 列出所有任务
bash scripts/local-pm.sh list

# 开始任务
bash scripts/local-pm.sh start epics/my-feature/001.md

# 完成任务
bash scripts/local-pm.sh done epics/my-feature/001.md

# 查看进度
bash scripts/local-pm.sh progress
```

---

## 🔄 从本地模式迁移到 GitHub 模式

当项目需要团队协作时：

### 步骤 1：配置 GitHub

```bash
# 创建 GitHub 仓库
gh repo create my-project --private

# 推送代码
git remote add origin git@github.com:username/my-project.git
git push -u origin main
```

### 步骤 2：转换任务为 GitHub Issues

创建脚本 `scripts/migrate-to-github.sh`：
```bash
#!/bin/bash

EPIC="$1"

for task_file in epics/$EPIC/*.md; do
  if [[ $task_file == */epic.md ]]; then
    continue
  fi

  # 提取任务信息
  title=$(grep "^title:" $task_file | cut -d: -f2-)
  body=$(sed -n '/^## 描述/,/^## /p' $task_file)

  # 创建 GitHub Issue
  issue_url=$(gh issue create --title "$title" --body "$body")
  issue_number=$(echo $issue_url | grep -oP '\d+$')

  # 更新任务文件
  echo "github: $issue_url" >> $task_file

  # 重命名文件
  mv $task_file epics/$EPIC/$issue_number.md

  echo "✓ 创建 Issue #$issue_number: $title"
done
```

运行迁移：
```bash
bash scripts/migrate-to-github.sh my-feature
```

### 步骤 3：切换到 GitHub 工作流

```bash
# 之后可以使用完整的 CCPM 命令
/pm:issue-start 1234
/pm:issue-sync 1234
```

---

## 🎯 本地模式 vs GitHub 模式对比

| 功能 | 本地模式 | GitHub 模式 |
|------|----------|-------------|
| 任务创建 | `/pm:epic-decompose` | `/pm:epic-oneshot` |
| 任务编号 | `001, 002, ...` | `#1234, #1235, ...` |
| 状态管理 | 手动编辑文件 | GitHub Issues |
| 进度同步 | Git commit | `/pm:issue-sync` |
| 团队协作 | 不支持 | 支持 |
| 评论/讨论 | 不支持 | GitHub Comments |
| 通知 | 不支持 | GitHub Notifications |
| 并行开发 | Git worktrees | Worktrees + GitHub |
| 审计轨迹 | Git history | Git + GitHub Issues |

---

## ⚠️ 常见问题

### Q1: 本地模式下如何知道下一个任务？
```bash
# 手动查看
cat epics/my-feature/ROADMAP.md

# 或使用脚本
bash scripts/local-pm.sh list | grep "pending"
```

### Q2: 如何追踪任务依赖？
```markdown
# 在任务文件中手动标记
---
depends_on:
  - local-001
  - local-002
---

任务 003 依赖任务 001 和 002 完成后才能开始。
```

### Q3: 本地模式适合多大的项目？
```
推荐：
- ✅ 个人项目（1-2 人）
- ✅ 原型/MVP（< 50 任务）
- ✅ 学习项目

不推荐：
- ❌ 团队项目（3+ 人）
- ❌ 大型项目（> 100 任务）
- ❌ 需要审查流程的项目
```

### Q4: 如何备份本地模式的数据？
```bash
# Git 是你的备份
git remote add backup /path/to/backup/
git push backup main

# 或使用 Git bundle
git bundle create project-backup.bundle --all

# 恢复
git clone project-backup.bundle restored-project/
```

---

## 📚 相关文档

- [Local Mode 设计](../LOCAL_MODE.md)
- [Epic 分解命令](../ccpm/commands/pm/epic-decompose.md)
- [上下文管理](./04-context-management.md)
- [迁移到 GitHub](../doc/MIGRATION.md)
