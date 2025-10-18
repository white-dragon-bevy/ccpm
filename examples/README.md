# CCPM 使用场景示例

本目录包含 CCPM（Claude Code PM）在各种实际开发场景下的详细操作指南。

## 📚 场景索引

### [01. 从零开始创建新功能](./01-new-feature-from-scratch.md)
**适用场景**：需要为项目添加全新功能，从产品需求到代码实现的完整流程。

**涵盖内容**：
- PRD 创建和头脑风暴
- Epic 技术规划
- 任务分解和同步
- 代理执行和监控
- 合并和部署

**推荐给**：首次使用 CCPM 的用户

**关键命令**：
```bash
/context:prime
/pm:prd-new <feature-name>
/pm:prd-parse <feature-name>
/pm:epic-oneshot <feature-name>
/pm:issue-start <issue-id>
```

---

### [02. 处理已有 GitHub Issue](./02-working-with-existing-issues.md)
**适用场景**：团队在 GitHub 上已有 Issues，需要纳入 CCPM 工作流。

**涵盖内容**：
- 单个 Issue 导入
- 批量 Issue 导入
- 从 Issue 创建完整工作流
- Issue 模板标准化
- 自动化导入 Webhook

**推荐给**：从现有项目迁移到 CCPM 的团队

**关键命令**：
```bash
gh issue view <issue-id>
/pm:issue-analyze <issue-id>
/pm:issue-start <issue-id>
```

---

### [03. 并行开发多个任务](./03-parallel-development.md)
**适用场景**：需要同时推进多个独立任务，最大化开发效率。

**涵盖内容**：
- 单任务多工作流（AI 自动并行）
- 多任务并行（团队协作）
- Git Worktrees 隔离
- 并行冲突检测
- 协调机制

**推荐给**：需要高效并行开发的个人或团队

**关键命令**：
```bash
/pm:issue-analyze <issue-id>
/pm:issue-start <issue-id>  # 自动并行
git worktree add <path> -b <branch>
```

---

### [04. 上下文管理的最佳实践](./04-context-management.md)
**适用场景**：管理项目上下文，让 AI 保持对项目的理解。

**涵盖内容**：
- 新项目初始化
- 每日开发会话
- 上下文刷新和更新
- 团队成员入职
- 跨 Epic 的上下文继承

**推荐给**：所有 CCPM 用户（必读）

**关键命令**：
```bash
/context:create
/context:prime
/context:update
```

---

### [05. 本地模式工作流](./05-local-mode-workflow.md)
**适用场景**：不使用 GitHub 或离线开发的完全本地工作模式。

**涵盖内容**：
- 本地初始化
- 本地任务管理
- 手动状态追踪
- 本地脚本工具
- 从本地迁移到 GitHub

**推荐给**：个人项目、原型开发、私密项目

**关键命令**：
```bash
/pm:init --local
/pm:epic-decompose <epic-name>  # 不同步
bash scripts/local-pm.sh list
```

---

### [06. 团队协作工作流](./06-team-collaboration.md)
**适用场景**：多人团队使用 CCPM 协作开发。

**涵盖内容**：
- 项目设置和规范
- 个人工作流
- 依赖协调
- Code Review 流程
- 团队同步机制

**推荐给**：3 人以上的开发团队

**关键命令**：
```bash
gh issue list --assignee @me
/pm:issue-start <issue-id>
/pm:issue-sync <issue-id>
gh pr create
```

---

### [07. 处理冲突和阻塞](./07-handling-conflicts-and-blockers.md)
**适用场景**：开发中遇到各种问题和障碍。

**涵盖内容**：
- Git 合并冲突解决
- 依赖阻塞处理
- 技术难题应对
- 需求变更管理
- 资源不足应对

**推荐给**：遇到问题时查阅

**关键命令**：
```bash
git rebase origin/main
git push --force-with-lease
gh issue edit <id> --add-label "blocked"
```

---

## 🎯 快速查找

### 按角色查找

**个人开发者**：
- ✅ [场景 1](./01-new-feature-from-scratch.md) - 从零开始
- ✅ [场景 4](./04-context-management.md) - 上下文管理
- ✅ [场景 5](./05-local-mode-workflow.md) - 本地模式

**团队 Lead**：
- ✅ [场景 1](./01-new-feature-from-scratch.md) - 创建新功能
- ✅ [场景 6](./06-team-collaboration.md) - 团队协作
- ✅ [场景 7](./07-handling-conflicts-and-blockers.md) - 处理冲突

**后端开发**：
- ✅ [场景 3](./03-parallel-development.md) - 并行开发
- ✅ [场景 6](./06-team-collaboration.md) - 团队协作

**前端开发**：
- ✅ [场景 2](./02-working-with-existing-issues.md) - 处理 Issue
- ✅ [场景 3](./03-parallel-development.md) - 并行开发

**DevOps**：
- ✅ [场景 2](./02-working-with-existing-issues.md) - 处理 Issue
- ✅ [场景 6](./06-team-collaboration.md) - 团队协作

### 按问题查找

**如何开始使用 CCPM？**
→ [场景 1](./01-new-feature-from-scratch.md)

**GitHub Issue 如何纳入 CCPM？**
→ [场景 2](./02-working-with-existing-issues.md)

**如何加快开发速度？**
→ [场景 3](./03-parallel-development.md)

**AI 总是忘记项目信息怎么办？**
→ [场景 4](./04-context-management.md)

**不想用 GitHub 可以吗？**
→ [场景 5](./05-local-mode-workflow.md)

**团队如何协作？**
→ [场景 6](./06-team-collaboration.md)

**遇到冲突怎么办？**
→ [场景 7](./07-handling-conflicts-and-blockers.md)

---

## 📖 学习路径

### 🌱 初学者路径

1. **第一步**：阅读 [场景 1](./01-new-feature-from-scratch.md)
   - 了解完整工作流
   - 掌握核心命令
   - 实践 PRD → Epic → Task → Code

2. **第二步**：阅读 [场景 4](./04-context-management.md)
   - 理解上下文系统
   - 学会维护项目记忆
   - 提高 AI 协作效率

3. **第三步**：根据需求选择
   - 个人项目 → [场景 5](./05-local-mode-workflow.md)
   - 团队项目 → [场景 6](./06-team-collaboration.md)

### 🚀 进阶路径

1. **并行开发**：[场景 3](./03-parallel-development.md)
   - 掌握 worktrees
   - 理解代理协调
   - 提升并行效率

2. **问题处理**：[场景 7](./07-handling-conflicts-and-blockers.md)
   - 冲突解决技巧
   - 阻塞应对策略
   - 团队协调方法

3. **实际应用**：
   - 在真实项目中实践
   - 根据团队情况调整工作流
   - 贡献你的经验

---

## 🛠️ 常用命令速查

### 初始化
```bash
/pm:init                  # 初始化 CCPM
/context:create           # 创建项目上下文
/context:prime            # 加载上下文
```

### PRD 和 Epic
```bash
/pm:prd-new <name>        # 创建 PRD
/pm:prd-parse <name>      # 转换为 Epic
/pm:epic-decompose <name> # 分解任务（本地）
/pm:epic-oneshot <name>   # 分解并同步（GitHub）
/pm:epic-show <name>      # 查看 Epic 状态
```

### 任务执行
```bash
/pm:next                  # 获取下一个任务
/pm:issue-analyze <id>    # 分析任务
/pm:issue-start <id>      # 启动任务
/pm:issue-sync <id>       # 同步进度
```

### 查询
```bash
/pm:status                # 项目总览
/pm:in-progress           # 进行中的任务
/pm:blocked               # 被阻塞的任务
```

### GitHub 集成
```bash
gh issue list             # 列出 Issues
gh issue view <id>        # 查看 Issue
gh issue edit <id>        # 编辑 Issue
gh pr create              # 创建 PR
```

### Git Worktrees
```bash
git worktree add <path> -b <branch>  # 创建 worktree
git worktree list                    # 列出 worktrees
git worktree remove <path>           # 删除 worktree
```

---

## 💡 提示和技巧

### 提高效率

1. **使用别名**：
```bash
# ~/.bashrc 或 ~/.zshrc
alias pmnext='/pm:next'
alias pmstart='/pm:issue-start'
alias pmsync='/pm:issue-sync'
alias ctxprime='/context:prime'
```

2. **自动化脚本**：
   - 参考 [场景 5](./05-local-mode-workflow.md) 中的 `local-pm.sh`
   - 创建团队专用的辅助脚本

3. **定期习惯**：
   - 每天早上：`/context:prime`
   - 每天晚上：`/context:update`
   - 完成任务：立即 `/pm:issue-sync`

### 避免常见错误

1. ❌ **跳过上下文加载**
   - ✅ 每次会话开始运行 `/context:prime`

2. ❌ **不同步进度**
   - ✅ 定期运行 `/pm:issue-sync`

3. ❌ **忽略冲突检测**
   - ✅ 并行开发前检查文件重叠

4. ❌ **上下文过时**
   - ✅ 重大变更后运行 `/context:update`

---

## 🤝 贡献

如果你有新的使用场景或改进建议：

1. 在 [GitHub Issues](https://github.com/your-org/ccpm/issues) 中提出
2. 提交 PR 添加新场景
3. 分享你的实践经验

---

## 📚 相关文档

- [CCPM 主文档](../README.md)
- [命令参考](../COMMANDS.md)
- [代理系统](../AGENTS.md)
- [上下文准确性](../CONTEXT_ACCURACY.md)
- [本地模式](../LOCAL_MODE.md)
- [Worktree 操作规范](../ccpm/rules/worktree-operations.md)
- [GitHub 操作规范](../ccpm/rules/github-operations.md)

---

## 📞 获取帮助

- [GitHub Discussions](https://github.com/your-org/ccpm/discussions)
- [Discord 社区](#)
- [文档站点](#)

---

**欢迎使用 CCPM！** 🚀

从 [场景 1](./01-new-feature-from-scratch.md) 开始你的旅程。
