# 场景 4：上下文管理的最佳实践

## 📋 场景描述

如何有效管理项目上下文，让 AI 在不同会话之间保持对项目的理解，避免重复探索代码库。

## 🎯 上下文系统概览

CCPM 的上下文分为三个层次：

```
全局上下文 (.claude/context/)
  ├── 项目基础：brief, vision, overview, progress
  └── 技术上下文：tech, structure, patterns, style-guide

Epic 上下文 (epics/{epic}/)
  ├── epic.md - Epic 定义和架构
  └── {issue}.md - 任务详情

会话上下文 (AI 记忆)
  └── 当前加载的信息
```

---

## 📖 场景实践

### 场景 1：新项目启动

#### 步骤 1：初始化 CCPM
```bash
cd new-project/
/pm:init
```

**输出**：
```
✅ CCPM 初始化完成

📁 已创建目录：
  - .claude/context/
  - .claude/epics/
  - ccpm/

🔧 已安装依赖：
  - gh CLI
  - gh-sub-issue 扩展

📋 下一步：
  1. /context:create - 创建项目上下文
  2. 配置 GitHub 仓库：编辑 ccpm.config
```

#### 步骤 2：创建项目上下文
```bash
/context:create
```

**AI 会做什么**：
1. **扫描项目结构**
   ```bash
   # AI 自动执行
   ls -R | head -100
   find . -name "package.json" -o -name "requirements.txt"
   git log --oneline -20
   ```

2. **分析技术栈**
   ```bash
   # 检测依赖
   cat package.json | jq .dependencies
   cat go.mod
   cat Cargo.toml
   ```

3. **识别架构模式**
   ```bash
   # 搜索关键模式
   grep -r "class.*Controller" src/
   grep -r "export.*Repository" src/
   ```

4. **生成 9 个上下文文件**
   ```
   .claude/context/
   ├── project-brief.md
   ├── project-vision.md
   ├── project-overview.md
   ├── progress.md
   ├── tech-context.md
   ├── project-structure.md
   ├── system-patterns.md
   ├── project-style-guide.md
   └── product-context.md
   ```

**预期输出**：
```
🔍 分析项目中...

📊 检测到：
  - 语言：TypeScript, Python
  - 框架：Next.js 14, FastAPI
  - 数据库：PostgreSQL, Redis
  - 架构：Monorepo (Turborepo)

📝 生成上下文文件：
  ✓ project-brief.md - 项目目标和范围
  ✓ tech-context.md - 技术栈和依赖
  ✓ project-structure.md - 目录结构
  ✓ system-patterns.md - 架构模式
  ... (9 个文件)

⚠️ 重要提示：
  这些文件是 AI 生成的，需要人工审查和修正

💡 建议：
  1. 审查每个文件的准确性
  2. 修正任何错误或遗漏
  3. 添加项目特定的约定
  4. 提交到 Git
```

#### 步骤 3：审查和完善上下文

```bash
# 查看生成的上下文
cat .claude/context/project-brief.md

# 如果需要修正
nano .claude/context/project-brief.md

# 或者让 AI 帮助完善
```

与 AI 交互：
```
你：project-brief.md 中的项目目标不太准确，我们的核心目标是...

AI：好的，我来更新 project-brief.md

[AI 更新文件]

你：再帮我检查 tech-context.md，确保所有依赖都列出来了

AI：好的，让我读取 package.json 和 requirements.txt...

[AI 更新依赖列表]
```

#### 步骤 4：提交上下文
```bash
git add .claude/context/
git commit -m "docs: add initial project context"
git push
```

---

### 场景 2：每日开发会话

#### 早上开始工作

```bash
# 1. 加载项目上下文
/context:prime
```

**输出**：
```
📖 加载项目上下文中...

✅ 已加载 9 个文件：
  - project-brief.md (1.2KB)
  - project-vision.md (0.8KB)
  - project-overview.md (2.1KB)
  - progress.md (1.5KB) [最近更新: 2 天前]
  - tech-context.md (3.2KB)
  - project-structure.md (2.8KB)
  - system-patterns.md (4.1KB)
  - project-style-guide.md (2.3KB)
  - product-context.md (1.9KB)

📊 项目概要：
  名称: TaskFlow
  技术栈: React 18, Node.js 20, PostgreSQL
  架构: Clean Architecture
  当前状态: Sprint 3 - 开发团队协作功能

🚀 最近进展：
  ✓ 完成用户认证系统
  ✓ 实现任务 CRUD
  🚧 正在开发团队协作功能

📋 待处理：
  - Issue #1234: 实现团队邀请 API
  - Issue #1235: 团队权限管理

现在你可以开始工作了！
运行 /pm:next 获取下一个任务。
```

#### 开发过程

```bash
# 2. 获取任务
/pm:next

# 3. 开始工作
/pm:issue-start 1234

# AI 已经知道：
# - 项目使用什么架构模式
# - 代码风格规范
# - 现有的模块结构
# - 依赖的库和版本
```

#### 晚上结束工作

```bash
# 4. 同步进度
/pm:issue-sync 1234

# 5. 更新上下文
/context:update
```

**`/context:update` 会做什么**：
```
🔍 检测变化...

📊 Git 变化：
  - 5 个新提交
  - 12 个文件修改
  - 新增 Socket.io 依赖

📝 更新文件：
  ✓ progress.md - 更新最新进展
  ✓ tech-context.md - 添加 Socket.io
  ⏭️ 跳过 project-brief.md (无变化)
  ⏭️ 跳过 project-vision.md (无变化)
  ... (其他文件)

✅ 上下文已更新

💡 建议：提交更新到 Git
```

```bash
# 6. 提交上下文更新
git add .claude/context/
git commit -m "docs: update context after implementing team API"
git push
```

---

### 场景 3：上下文过时了

#### 症状识别

你发现 AI 给出的建议不准确：
```
AI：根据项目结构，你应该在 src/controllers/ 中创建控制器

你：等等，我们已经迁移到 Clean Architecture了，现在是 src/application/use-cases/

AI：抱歉，让我更新理解...
```

这说明上下文过时了。

#### 刷新上下文

```bash
# 方案 A：部分更新
/context:update
```

**适用于**：最近的代码改动

```bash
# 方案 B：完全重建
/context:create --regenerate
```

**适用于**：重大架构重构、技术栈迁移

**输出**：
```
⚠️ 警告：这会覆盖现有上下文文件

是否继续？ [y/N] y

🔄 重新分析项目...

📊 检测到重大变化：
  - 架构从 MVC 迁移到 Clean Architecture
  - 新增 Domain 层
  - 目录结构重组

📝 更新的文件：
  ✓ project-structure.md - 完全重写
  ✓ system-patterns.md - 更新架构模式
  ✓ tech-context.md - 刷新依赖

⚠️ 请审查更新以确保准确性
```

---

### 场景 4：团队成员接手项目

新成员 Bob 加入项目：

#### Bob 的操作

```bash
# 1. 克隆仓库
git clone git@github.com:team/project.git
cd project/

# 2. 加载上下文
/context:prime
```

**Bob 看到**：
```
📖 加载项目上下文...

✅ 已了解项目：
  - 目标：构建团队协作的任务管理工具
  - 技术栈：React 18, Node.js 20, PostgreSQL
  - 架构：Clean Architecture + DDD
  - 编码规范：Prettier, ESLint, 命名采用 camelCase

📚 关键文档：
  - 查看 project-brief.md 了解项目背景
  - 查看 system-patterns.md 了解架构设计
  - 查看 project-style-guide.md 了解编码规范

🚀 快速上手：
  1. npm install
  2. cp .env.example .env
  3. npm run db:migrate
  4. npm run dev

运行 /pm:in-progress 查看当前任务
```

Bob 可以立即开始工作，无需花几天时间探索代码库。

---

### 场景 5：跨 Epic 的上下文继承

#### Epic A：用户认证系统
```bash
cd project/
/pm:epic-decompose user-auth
/pm:epic-start-worktree user-auth

cd ../epic-user-auth/
/pm:issue-start 1001
```

**上下文**：
- AI 读取 `.claude/context/`（全局）
- AI 读取 `epics/user-auth/epic.md`（Epic 特定）
- AI 读取 `epics/user-auth/1001.md`（任务特定）

#### Epic B：团队协作（依赖 Epic A）
```bash
cd project/
/pm:epic-decompose team-collaboration

# 在 epic.md 中声明依赖
```

`epics/team-collaboration/epic.md`：
```markdown
---
dependencies:
  - epic: user-auth
    reason: 需要认证系统提供的用户会话
---

## 依赖说明
团队协作功能需要用户认证系统已完成：
- 用户会话管理
- JWT Token 验证
- 权限系统基础

## 架构集成
- 复用 `src/auth/middleware/authenticate.ts`
- 扩展 `src/auth/types.ts` 添加团队角色
```

AI 启动任务时自动理解依赖关系。

---

## 🎯 上下文管理最佳实践

### 1. 定期更新

```bash
# 建议频率
- 每天结束工作: /context:update
- 每周回顾: 审查 progress.md
- 重大变更后: /context:create --regenerate
```

### 2. 版本控制策略

```bash
# .gitignore
.claude/context/progress.md          # 频繁变动，不提交
.claude/epics/*/updates/             # 临时进度，不提交

# 提交的文件
.claude/context/project-*.md         # 稳定的项目信息
.claude/context/tech-context.md      # 技术栈变更时提交
.claude/context/system-patterns.md   # 架构文档
```

### 3. 准确性验证

```bash
# 创建后立即验证
/context:create

# 逐个审查文件
for file in .claude/context/*.md; do
  echo "审查: $file"
  cat $file
  read -p "准确吗？(y/n/skip) " answer
  # 根据回答调整
done
```

### 4. 上下文大小控制

```bash
# 检查上下文大小
du -sh .claude/context/

# 如果超过 100KB，考虑精简：
# - 删除过时的示例
# - 提取详细文档到单独的 docs/
# - 只保留概要信息
```

---

## 🎯 完整命令序列

**新项目**：
```bash
/pm:init
/context:create
# 审查和修正文件
git add .claude/
git commit -m "docs: initial context"
```

**每日工作流**：
```bash
# 早上
/context:prime

# 工作...
/pm:next
/pm:issue-start <id>

# 晚上
/pm:issue-sync <id>
/context:update
git add .claude/context/progress.md
git commit -m "docs: update progress"
```

**团队新成员**：
```bash
git clone <repo>
/context:prime
/pm:in-progress
```

---

## ⚠️ 常见问题

### Q1: 上下文文件太大，加载慢？
```bash
# 精简策略
- 删除冗长的示例代码
- 将详细文档移到 docs/
- 只保留关键信息

# 或者分批加载
/context:prime --files=brief,overview,progress
```

### Q2: AI 的建议和实际代码不一致？
```bash
# 这说明上下文过时了
/context:update

# 或重建
/context:create --regenerate
```

### Q3: 如何处理多个分支的上下文？
```bash
# 上下文应该在主分支维护
# Epic 分支可以有临时的上下文更新

cd project/
/context:update               # 更新主分支

cd ../epic-worktree/
# 不要运行 /context:update
# 只在主仓库更新全局上下文
```

### Q4: 团队成员修改上下文冲突怎么办？
```bash
# 建议：只有一个人负责维护全局上下文
# 其他人通过 PR 提议修改

git checkout main
/context:update
git push

# 其他成员
git pull origin main
/context:prime  # 重新加载
```

---

## 📚 相关文档

- [上下文创建命令](../ccpm/commands/context/create.md)
- [上下文更新命令](../ccpm/commands/context/update.md)
- [上下文准确性指南](../CONTEXT_ACCURACY.md)
- [项目记忆系统](../ccpm/context/README.md)
