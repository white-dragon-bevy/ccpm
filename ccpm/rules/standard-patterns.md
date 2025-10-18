# 命令标准模式

本文件定义了所有命令应遵循的通用模式，以保持一致性和简洁性。

## 核心原则

1. **快速失败** - 检查关键先决条件，然后继续
2. **信任系统** - 不要过度验证很少失败的东西
3. **清晰的错误** - 当某些失败时，准确地说明什么以及如何修复
4. **最小输出** - 显示重要的内容，跳过装饰

## 标准验证

### 最小预检
只检查绝对必要的：
```markdown
## Quick Check
1. If command needs specific directory/file:
   - Check it exists: `test -f {file} || echo "❌ {file} not found"`
   - If missing, tell user exact command to fix it
2. If command needs GitHub:
   - Assume `gh` is authenticated (it usually is)
   - Only check on actual failure
```

### 日期时间处理
```markdown
Get current datetime: `date -u +"%Y-%m-%dT%H:%M:%SZ"`
```
不要重复完整说明 - 只引用一次 `/rules/datetime.md`。

### 错误消息
保持简短和可操作：
```markdown
❌ {What failed}: {Exact solution}
Example: "❌ Epic not found: Run /pm:prd-parse feature-name"
```

## 标准输出格式

### 成功输出
```markdown
✅ {Action} complete
  - {Key result 1}
  - {Key result 2}
Next: {Single suggested action}
```

### 列表输出
```markdown
{Count} {items} found:
- {item 1}: {key detail}
- {item 2}: {key detail}
```

### 进度输出
```markdown
{Action}... {current}/{total}
```

## 文件操作

### 检查并创建
```markdown
# 不要请求许可，只创建需要的
mkdir -p .claude/{directory} 2>/dev/null
```

### 带回退的读取
```markdown
# 尝试读取，如果缺失则继续
if [ -f {file} ]; then
  # Read and use file
else
  # Use sensible default
fi
```

## GitHub 操作

### 信任 gh CLI
```markdown
# 不要预先检查身份验证，只尝试操作
gh {command} || echo "❌ GitHub CLI failed. Run: gh auth login"
```

### 简单的 Issue 操作
```markdown
# 一次调用获取所需内容
gh issue view {number} --json state,title,body
```

## 要避免的常见模式

### 不要：过度验证
```markdown
# 坏 - 太多检查
1. Check directory exists
2. Check permissions
3. Check git status
4. Check GitHub auth
5. Check rate limits
6. Validate every field
```

### 要做：检查要点
```markdown
# 好 - 只检查需要的
1. Check target exists
2. Try the operation
3. Handle failure clearly
```

### 不要：详细输出
```markdown
# 坏 - 信息太多
🎯 Starting operation...
📋 Validating prerequisites...
✅ Step 1 complete
✅ Step 2 complete
📊 Statistics: ...
💡 Tips: ...
```

### 要做：简洁输出
```markdown
# 好 - 只有结果
✅ Done: 3 files created
Failed: auth.test.js (syntax error - line 42)
```

### 不要：问太多问题
```markdown
# 坏 - 太互动
"Continue? (yes/no)"
"Overwrite? (yes/no)"
"Are you sure? (yes/no)"
```

### 要做：智能默认
```markdown
# 好 - 使用合理默认继续
# 只在破坏性或模糊时询问
"This will delete 10 files. Continue? (yes/no)"
```

## 快速参考

### 仅基本工具
- 读取/列表操作：`Read, LS`
- 文件创建：`Read, Write, LS`
- GitHub 操作：添加 `Bash`
- 复杂分析：添加 `Task`（谨慎使用）

### 状态指示器
- ✅ 成功（谨慎使用）
- ❌ 错误（始终带解决方案）
- ⚠️ 警告（仅在需要操作时）
- 正常输出不用表情符号

### 退出策略
- 成功：简短确认
- 失败：清晰的错误 + 确切的修复
- 部分：显示哪些成功，哪些失败

## 记住

**简单不是简化** - 我们仍然正确处理错误，只是不试图防止每一个可能的边缘情况。我们相信：
- 文件系统通常工作
- GitHub CLI 通常已认证
- Git 仓库通常有效
- 用户知道他们在做什么

专注于快乐路径，当事情出错时优雅地失败。
