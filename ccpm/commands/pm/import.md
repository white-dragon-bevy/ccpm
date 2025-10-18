---
allowed-tools: Bash, Read, Write, LS
---

# Import

将现有 GitHub issue 导入 PM 系统。

## 用法
```
/pm:import [--epic <epic_name>] [--label <label>]
```

选项：
- `--epic` - 导入到特定 epic
- `--label` - 仅导入具有特定标签的 issue
- 无参数 - 导入所有未跟踪的 issue

## 说明

### 1. 获取 GitHub Issue

```bash
# 根据过滤器获取 issue
if [[ "$ARGUMENTS" == *"--label"* ]]; then
  gh issue list --label "{label}" --limit 1000 --json number,title,body,state,labels,createdAt,updatedAt
else
  gh issue list --limit 1000 --json number,title,body,state,labels,createdAt,updatedAt
fi
```

### 2. 识别未跟踪的 Issue

对于每个 GitHub issue：
- 搜索本地文件以匹配 github URL
- 如果未找到，则它是未跟踪的，需要导入

### 3. 对 Issue 分类

基于标签：
- 具有 "epic" 标签的 issue → 创建 epic 结构
- 具有 "task" 标签的 issue → 在适当的 epic 中创建任务
- 具有 "epic:{name}" 标签的 issue → 分配到该 epic
- 无 PM 标签 → 询问用户或在 "imported" epic 中创建

### 4. 创建本地结构

对于要导入的每个 issue：

**如果是 Epic：**
```bash
mkdir -p .claude/epics/{epic_name}
# 使用 GitHub 内容和 frontmatter 创建 epic.md
```

**如果是任务：**
```bash
# 查找下一个可用编号（001.md, 002.md 等）
# 使用 GitHub 内容创建任务文件
```

设置 frontmatter：
```yaml
name: {issue_title}
status: {根据 GitHub 状态为 open|closed}
created: {GitHub createdAt}
updated: {GitHub updatedAt}
github: https://github.com/{org}/{repo}/issues/{number}
imported: true
```

### 5. 输出

```
📥 导入完成

已导入：
  Epic：{count}
  任务：{count}

已创建的结构：
  {epic_1}/
    - {count} 个任务
  {epic_2}/
    - {count} 个任务

已跳过（已跟踪）：{count}

下一步：
  运行 /pm:status 查看导入的工作
  运行 /pm:sync 确保完全同步
```

## 重要提示

在 frontmatter 中保留所有 GitHub 元数据。
使用 `imported: true` 标志标记导入的文件。
不要覆盖现有的本地文件。