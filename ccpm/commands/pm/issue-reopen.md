---
allowed-tools: Bash, Read, Write, LS
---

# Issue 重新打开

重新打开已关闭的 issue。

## 用法
```
/pm:issue-reopen <issue_number> [reason]
```

## 说明

### 1. 查找本地任务文件

在 frontmatter 中搜索带有 `github:.*issues/$ARGUMENTS` 的任务文件。
如果未找到："❌ issue #$ARGUMENTS 没有本地任务"

### 2. 更新本地状态

获取当前日期时间：`date -u +"%Y-%m-%dT%H:%M:%SZ"`

更新任务文件 frontmatter：
```yaml
status: open
updated: {current_datetime}
```

### 3. 重置进度

如果进度文件存在：
- 保留原始开始日期
- 重置完成度为先前的值或 0%
- 添加关于重新打开及原因的说明

### 4. 在 GitHub 上重新打开

```bash
# 带评论重新打开
echo "🔄 重新打开 issue

原因：$ARGUMENTS

---
重新打开于：{timestamp}" | gh issue comment $ARGUMENTS --body-file -

# 重新打开 issue
gh issue reopen $ARGUMENTS
```

### 5. 更新 Epic 进度

重新计算 epic 进度，此任务现在再次打开。

### 6. 输出

```
🔄 已重新打开 issue #$ARGUMENTS
  原因：{reason_if_provided}
  Epic 进度：{updated_progress}%

使用以下命令开始工作：/pm:issue-start $ARGUMENTS
```

## 重要注意事项

保留进度文件中的工作历史。
不要删除先前的进度，只重置状态。
