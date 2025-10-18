---
allowed-tools: Bash, Read, LS
---

# Issue 状态

检查 issue 状态（打开/关闭）和当前状态。

## 用法
```
/pm:issue-status <issue_number>
```

## 说明

您正在检查 GitHub issue 的当前状态并提供快速状态报告：**Issue #$ARGUMENTS**

### 1. 获取 Issue 状态
使用 GitHub CLI 获取当前状态：
```bash
gh issue view #$ARGUMENTS --json state,title,labels,assignees,updatedAt
```

### 2. 状态显示
显示简洁的状态信息：
```
🎫 Issue #$ARGUMENTS：{Title}

📊 状态：{OPEN/CLOSED}
   最后更新：{timestamp}
   受让人：{assignee or "未分配"}

🏷️ 标签：{label1}、{label2}、{label3}
```

### 3. Epic 上下文
如果 issue 是 epic 的一部分：
```
📚 Epic 上下文：
   Epic：{epic_name}
   Epic 进度：{completed_tasks}/{total_tasks} 任务完成
   此任务：第 {task_position} / {total_tasks}
```

### 4. 本地同步状态
检查本地文件是否同步：
```
💾 本地同步：
   本地文件：{exists/missing}
   最后本地更新：{timestamp}
   同步状态：{in_sync/needs_sync/local_ahead/remote_ahead}
```

### 5. 快速状态指示器
使用清晰的视觉指示器：
- 🟢 打开且就绪
- 🟡 打开但有阻塞项
- 🔴 打开且逾期
- ✅ 关闭且完成
- ❌ 关闭但未完成

### 6. 可操作的下一步
基于状态，建议操作：
```
🚀 建议操作：
   - 开始工作：/pm:issue-start $ARGUMENTS
   - 同步更新：/pm:issue-sync $ARGUMENTS
   - 关闭 issue：gh issue close #$ARGUMENTS
   - 重新打开 issue：gh issue reopen #$ARGUMENTS
```

### 7. 批量状态
如果检查多个 issues，支持逗号分隔的列表：
```
/pm:issue-status 123,124,125
```

保持输出简洁但信息丰富，非常适合 Issue #$ARGUMENTS 开发期间的快速状态检查。
