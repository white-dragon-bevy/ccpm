# 场景 2：处理已有 GitHub Issue

## 📋 场景描述

你的团队在 GitHub 上创建了 Issues，或者你需要处理由其他成员创建的任务。这个场景展示如何将外部 Issue 纳入 CCPM 工作流。

**示例**：GitHub Issue #456 报告了一个登录超时的 bug。

## 🎯 前置条件

- GitHub Issue 已存在
- 你有仓库的访问权限
- CCPM 已初始化

## 📖 处理流程

### 方式 1：将单个 Issue 纳入 CCPM

#### 1.1 查看 Issue 详情
```bash
gh issue view 456
```

**输出**：
```
Bug: 登录超时问题 #456
Status: Open
Labels: bug, priority:high

Body:
用户登录时经常遇到超时错误（30秒后超时）。
后端日志显示数据库查询耗时过长。

Steps to reproduce:
1. 打开登录页面
2. 输入用户名和密码
3. 点击登录
4. 等待 30+ 秒后看到超时错误
```

#### 1.2 确定所属 Epic

**选项 A：Issue 属于现有 Epic**
```bash
# 查看现有 epics
ls epics/

# 假设这个 bug 属于 'user-auth' epic
# 在 epic 目录下创建任务文件
```

**选项 B：Issue 是独立任务（无 Epic）**
```bash
# 为独立 bug 创建一个小 epic
/pm:epic-new bug-fixes-auth
```

#### 1.3 创建任务文件关联 Issue

手动创建任务文件：
```bash
# 使用 Issue 编号命名
touch epics/user-auth/456.md
```

编辑 `epics/user-auth/456.md`：
```markdown
---
id: 456
title: 修复登录超时问题
github: https://github.com/owner/repo/issues/456
epic: user-auth
status: pending
priority: high
type: bug
created: 2025-01-15T14:00:00Z
---

# Issue #456: 修复登录超时问题

## 问题描述
用户登录时数据库查询耗时过长，导致 30 秒超时。

## 根因分析
需要调查：
- 数据库查询语句
- 是否缺少索引
- 是否有 N+1 查询问题

## Acceptance Criteria
- [ ] 登录响应时间 < 3 秒
- [ ] 数据库查询优化
- [ ] 添加性能测试
- [ ] 更新监控告警

## 影响文件
- `src/auth/login.ts`
- `db/queries/user.sql`
- `tests/auth/login.spec.ts`
```

#### 1.4 分析任务
```bash
/pm:issue-analyze 456
```

**AI 会分析**：
- 需要修改哪些文件
- 是否需要多个工作流
- 是否可以并行执行

**生成**：`epics/user-auth/456-analysis.md`

#### 1.5 开始执行
```bash
/pm:issue-start 456
```

---

### 方式 2：批量导入 GitHub Issues

#### 2.1 列出待处理的 Issues
```bash
gh issue list --label "needs-triage" --json number,title,labels
```

**输出**：
```json
[
  {
    "number": 456,
    "title": "登录超时问题",
    "labels": ["bug", "priority:high"]
  },
  {
    "number": 457,
    "title": "密码重置邮件不发送",
    "labels": ["bug", "priority:medium"]
  }
]
```

#### 2.2 创建或识别 Epic

```bash
# 如果这些 Issues 属于同一主题
/pm:epic-new bug-fixes-jan2025
```

#### 2.3 批量创建任务文件

创建脚本 `scripts/import-issues.sh`：
```bash
#!/bin/bash

EPIC_NAME="bug-fixes-jan2025"
ISSUES=(456 457)

for ISSUE_ID in "${ISSUES[@]}"; do
  # 获取 Issue 详情
  ISSUE_DATA=$(gh issue view $ISSUE_ID --json title,body,labels)
  TITLE=$(echo $ISSUE_DATA | jq -r '.title')

  # 创建任务文件
  cat > epics/$EPIC_NAME/$ISSUE_ID.md <<EOF
---
id: $ISSUE_ID
title: $TITLE
github: https://github.com/owner/repo/issues/$ISSUE_ID
epic: $EPIC_NAME
status: pending
imported: $(date -u +"%Y-%m-%dT%H:%M:%SZ")
---

# Issue #$ISSUE_ID: $TITLE

See GitHub Issue for details.
EOF

  echo "✓ 导入 Issue #$ISSUE_ID"
done
```

运行脚本：
```bash
bash scripts/import-issues.sh
```

#### 2.4 逐个分析和执行
```bash
/pm:issue-analyze 456
/pm:issue-start 456

# 完成后
/pm:issue-sync 456
```

---

### 方式 3：从 Issue 创建完整工作流

适用于：Issue 描述了一个功能请求（不仅仅是 bug）

#### 3.1 将 Issue 转换为 PRD
```bash
# 手动提取 Issue 内容创建 PRD
# 或使用 AI 辅助
```

与 AI 交互：
```
你：帮我把 GitHub Issue #458 转换为 PRD

AI：我需要读取 Issue 内容。运行以下命令：
    gh issue view 458 --json body

你：[粘贴 Issue body]

AI：[分析并创建 PRD]
    已创建 prds/feature-from-issue-458.md

    建议的下一步：
    1. 审查 PRD 并完善
    2. /pm:prd-parse feature-from-issue-458
    3. /pm:epic-oneshot feature-from-issue-458
```

#### 3.2 关联 Epic 到原始 Issue

在 `epics/feature-from-issue-458/epic.md` 中添加：
```markdown
---
source_issue: 458
github_parent: https://github.com/owner/repo/issues/458
---
```

同步时，将 Epic 的子任务关联为原始 Issue 的子任务。

---

## 🔄 处理外部创建的 Issue 的最佳实践

### 1. 定期审查机制
```bash
# 每日例行检查
gh issue list --label "needs-triage" --state open

# 将 Issue 分类
# - 属于现有 Epic → 创建任务文件并关联
# - 独立 bug → 创建小 epic
# - 功能请求 → 转换为 PRD
```

### 2. Issue 模板标准化

在 `.github/ISSUE_TEMPLATE/` 中添加：

**Bug 模板**：
```markdown
---
name: Bug Report
about: 报告一个问题
labels: bug
---

## 问题描述
简要描述问题...

## 复现步骤
1. ...

## 预期行为
应该发生什么？

## 实际行为
实际发生了什么？

## 影响范围
[ ] 阻塞功能
[ ] 影响用户体验
[ ] 安全问题

## CCPM Meta (由维护者填写)
- Epic:
- Priority:
- Estimated Effort:
```

### 3. 自动化导入 Webhook

使用 GitHub Actions 自动创建任务文件：

`.github/workflows/issue-to-ccpm.yml`：
```yaml
name: Import Issue to CCPM

on:
  issues:
    types: [labeled]

jobs:
  import:
    if: github.event.label.name == 'ccpm:import'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Create Task File
        run: |
          ISSUE_ID=${{ github.event.issue.number }}
          EPIC="triage"  # 默认 epic

          mkdir -p epics/$EPIC
          cat > epics/$EPIC/$ISSUE_ID.md <<EOF
          ---
          id: $ISSUE_ID
          title: ${{ github.event.issue.title }}
          github: ${{ github.event.issue.html_url }}
          epic: $EPIC
          status: pending
          auto_imported: true
          ---

          # Issue #$ISSUE_ID

          Auto-imported from GitHub Issue.
          EOF

      - name: Commit
        run: |
          git config user.name "CCPM Bot"
          git config user.email "bot@ccpm"
          git add epics/
          git commit -m "chore: import Issue #$ISSUE_ID to CCPM"
          git push
```

使用方式：
```bash
# 给 Issue 添加标签即可自动导入
gh issue edit 456 --add-label "ccpm:import"
```

---

## 🎯 完整命令序列

**单个 Issue**：
```bash
# 1. 查看 Issue
gh issue view 456

# 2. 创建任务文件（手动或脚本）
touch epics/user-auth/456.md
# 编辑 frontmatter 和内容

# 3. 分析和执行
/pm:issue-analyze 456
/pm:issue-start 456
/pm:issue-sync 456
```

**批量 Issues**：
```bash
# 1. 列出 Issues
gh issue list --label "needs-triage"

# 2. 创建 Epic
/pm:epic-new bug-fixes-batch

# 3. 批量导入（脚本）
bash scripts/import-issues.sh

# 4. 逐个处理
for issue in 456 457 458; do
  /pm:issue-analyze $issue
  /pm:issue-start $issue
done
```

---

## ⚠️ 常见问题

### Q1: Issue 没有足够的信息怎么办？
```bash
# 在 GitHub 上请求更多信息
gh issue comment 456 --body "需要更多信息：\n- 复现步骤\n- 错误日志\n- 环境信息"

# 添加 'needs-info' 标签
gh issue edit 456 --add-label "needs-info"

# 暂时不创建任务文件，等信息完善后再处理
```

### Q2: Issue 需要拆分为多个任务？
```bash
# 方式 1：手动拆分
# 创建子 Issues
gh issue create --title "子任务 1" --body "..." --label "sub-task"

# 使用 gh-sub-issue 关联
gh issue sub 456 789  # 789 是子 Issue

# 方式 2：在 CCPM 中拆分
# 创建多个任务文件，都引用原始 Issue 456
epics/user-auth/456-1.md  # 数据库优化
epics/user-auth/456-2.md  # 添加缓存
epics/user-auth/456-3.md  # 性能测试
```

### Q3: Issue 已经在外部开始工作了？
```bash
# 导入时标记为 in-progress
echo "status: in-progress" >> epics/user-auth/456.md

# 同步现有进度
# 在任务文件中记录已完成的部分
```

### Q4: 如何处理重复的 Issues？
```bash
# 在 GitHub 上关闭重复
gh issue close 457 --comment "重复 #456"

# 不需要在 CCPM 中创建任务文件
```

---

## 📚 相关文档

- [Issue 分析命令](../doc/COMMANDS_ZH.md#issue-analyze)
- [Issue 启动命令](../doc/COMMANDS_ZH.md#issue-start)
- [GitHub 集成](../doc/GITHUB_INTEGRATION.md)
- [批量操作最佳实践](../doc/BATCH_OPERATIONS.md)
