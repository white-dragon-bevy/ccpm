# Claude Hooks 配置

## Bash Worktree 修复 Hook

此 hook 自动修复在 git worktree 中工作时 Bash 工具的目录重置问题。

### 问题

Bash 工具在每个命令后都会重置到主项目目录，使得在 worktree 中工作时无法避免手动为每个命令添加 `cd /path/to/worktree &&` 前缀。

### 解决方案

pre-tool-use hook 自动检测何时处于 worktree 中，并为所有 Bash 命令注入必要的 `cd` 前缀。

### 工作原理

1. **检测**：在任何 Bash 命令执行前，hook 检查 `.git` 是文件（worktree）还是目录（主仓库）
2. **注入**：如果在 worktree 中，则在命令前添加 `cd /absolute/path/to/worktree && `
3. **透明性**：代理无需了解这一点 - 它自动发生

### 配置

添加到 `.claude/settings.json`：

```json
{
  "hooks": {
    "pre-tool-use": {
      "Bash": {
        "enabled": true,
        "script": ".claude/hooks/bash-worktree-fix.sh",
        "apply_to_subagents": true
      }
    }
  }
}
```

### 测试

测试 hook：

```bash
# 启用调试模式
export CLAUDE_HOOK_DEBUG=true

# 在主仓库中测试（应直接通过）
.claude/hooks/bash-worktree-fix.sh "ls -la"

# 在 worktree 中测试（应注入 cd）
cd /path/to/worktree
.claude/hooks/bash-worktree-fix.sh "npm install"
# 输出: cd "/path/to/worktree" && npm install
```

### 高级特性

脚本处理：

- 后台进程（`&`）
- 管道命令（`|`）
- 环境变量前缀（`VAR=value command`）
- 已包含 `cd` 的命令
- 使用绝对路径的命令
- 使用 `CLAUDE_HOOK_DEBUG=true` 进行调试日志

### 处理的边缘情况

1. **防止双重前缀**：如果命令已以 `cd` 开头，则不会添加前缀
2. **绝对路径**：对使用绝对路径的命令跳过注入
3. **特殊命令**：对不需要上下文的 `pwd`、`echo`、`export` 等跳过
4. **后台进程**：正确处理命令末尾的 `&`
5. **管道链**：仅在管道链的开头注入

### 故障排除

如果 hook 不工作：

1. **验证 hook 是可执行的：**
   ```bash
   chmod +x .claude/hooks/bash-worktree-fix.sh
   ```

2. **启用调试日志以查看发生了什么：**
   ```bash
   export CLAUDE_HOOK_DEBUG=true
   ```

3. **使用示例命令手动测试 hook：**
   ```bash
   cd /path/to/worktree
   .claude/hooks/bash-worktree-fix.sh "npm test"
   ```

4. **检查 settings.json 是否为有效 JSON：**
   ```bash
   cat .claude/settings.json | python -m json.tool
   ```

### 与 Claude 集成

配置后，此 hook 将：

- 自动应用于所有 Bash 工具调用
- 适用于主代理和子代理
- 对用户完全透明
- 消除对 worktree 特定指令的需求

### 结果

有了此 hook，代理可以自然地在 worktree 中工作：

**代理编写：**

```bash
npm install
git status
npm run build
```

**Hook 转换为：**

```bash
cd /path/to/my/project/epic-feature && npm install
cd /path/to/my/project/epic-feature && git status
cd /path/to/my/project/epic-feature && npm run build
```

**代理无需了解或关心 worktree 上下文！**
