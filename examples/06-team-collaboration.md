# 场景 6：团队协作工作流

## 📋 场景描述

多个开发者使用 CCPM 在同一项目上协作，避免冲突，保持进度同步。

**团队设置**：
- Alice: 后端开发
- Bob: 前端开发
- Charlie: DevOps
- 你: 团队 Lead

## 🎯 前置条件

- GitHub 仓库已配置
- 所有成员有仓库访问权限
- CCPM 已初始化

---

## 📖 团队工作流程

### 阶段 1：项目设置（Lead 负责）

#### 1.1 初始化 CCPM
```bash
cd project/
/pm:init
/context:create
```

#### 1.2 配置团队规范

创建 `.claude/rules/team-workflow.md`：
```markdown
# 团队工作流程

## 分支策略
- `main`: 稳定版本
- `epic/{name}`: Epic 开发分支
- `task/{issue-id}`: 个人任务分支

## 任务认领
1. 从 `/pm:next` 获取任务
2. 在 GitHub 上分配给自己：`gh issue edit <id> --add-assignee @me`
3. 开始工作：`/pm:issue-start <id>`

## 提交规范
- 格式：`type(scope): description #issue`
- 类型：feat, fix, docs, style, refactor, test, chore

## 同步频率
- 每天至少一次：`/pm:issue-sync <id>`
- 完成任务时：立即同步并通知团队
```

#### 1.3 创建第一个 Epic
```bash
/pm:prd-new user-auth
/pm:prd-parse user-auth
/pm:epic-oneshot user-auth
```

**GitHub 创建的 Issues**：
```
Epic #100: 用户认证系统
  ├── #101: 数据库 schema [backend]
  ├── #102: 登录 API [backend]
  ├── #103: 注册 API [backend]
  ├── #104: 登录 UI [frontend]
  └── #105: CI/CD 配置 [devops]
```

#### 1.4 分配任务
```bash
# Alice: 后端任务
gh issue edit 101 --add-assignee alice
gh issue edit 102 --add-assignee alice
gh issue edit 103 --add-assignee alice

# Bob: 前端任务
gh issue edit 104 --add-assignee bob

# Charlie: DevOps
gh issue edit 105 --add-assignee charlie
```

---

### 阶段 2：Alice 的工作流（后端开发）

#### 2.1 早上开始工作
```bash
cd project/
git checkout main
git pull origin main

# 加载上下文
/context:prime
```

#### 2.2 查看分配给自己的任务
```bash
gh issue list --assignee @me --state open
```

**输出**：
```
#101  数据库 schema           [backend, priority:high]
#102  登录 API                [backend]
#103  注册 API                [backend]
```

#### 2.3 开始第一个任务
```bash
/pm:issue-start 101
```

**输出**：
```
🔍 分析 Issue #101...
✓ 识别 1 个工作流

🌲 Worktree 设置：
  ✓ 创建 worktree: ../epic-user-auth/
  ✓ 切换到 worktree

🤖 启动代理：
  ✓ 代理处理数据库 schema

📍 你现在在：../epic-user-auth/
```

#### 2.4 工作期间定期同步
```bash
# 每隔几小时或完成子任务时
/pm:issue-sync 101
```

**GitHub Issue #101 更新**：
```markdown
<!-- Bot Comment -->
**进度更新** (2025-01-15 14:30)

已完成：
- [x] 创建 users 表
- [x] 创建 sessions 表
- [ ] 添加索引（进行中）

修改的文件：
- `db/schema/users.sql`
- `db/schema/sessions.sql`

下一步：添加索引并测试迁移
```

#### 2.5 完成任务
```bash
# 确保所有 acceptance criteria 满足
/pm:issue-sync 101 --complete
```

**GitHub**：
- Issue #101 状态 → Closed
- 添加标签 `status:completed`
- 评论：完成总结

#### 2.6 开始下一个任务
```bash
cd ../project/
/pm:next
# → 返回 Issue #102

/pm:issue-start 102
```

---

### 阶段 3：Bob 的工作流（前端开发）

#### 3.1 Bob 的设置
```bash
git clone git@github.com:team/project.git
cd project/

# 加载上下文（Alice 创建的）
/context:prime
```

**输出**：
```
📖 已加载项目上下文

✅ 了解项目：
  - 架构：Clean Architecture
  - 后端：Node.js + Express
  - 前端：React 18 + TypeScript
  - 状态管理：Zustand

📋 你的任务：
  #104: 登录 UI [frontend]

💡 前置条件：
  Issue #102（登录 API）需要先完成
```

#### 3.2 等待依赖
```bash
# 检查依赖状态
gh issue view 102
```

**输出**：
```
#102: 登录 API
Status: Open
Assignee: @alice
Labels: backend, in-progress

（Alice 还在开发中）
```

**Bob 的选择**：
1. **等待 Alice**（如果依赖强）
2. **使用 Mock API 并行开发**（推荐）

#### 3.3 使用 Mock 并行开发
```bash
/pm:issue-start 104
```

Bob 与 AI 交互：
```
AI：Issue #104 依赖 #102（登录 API），但 API 还未完成。
    建议使用 Mock API 先开发 UI。

Bob：好的，使用 Mock

AI：我会创建 Mock API 响应，让你可以独立开发 UI。
    等 Alice 完成后，只需要替换 API 端点。

Bob：开始吧
```

#### 3.4 Bob 的进度同步
```bash
/pm:issue-sync 104
```

**GitHub Issue #104**：
```markdown
**进度更新**

已完成：
- [x] 登录表单组件
- [x] 表单验证
- [x] 使用 Mock API 测试

待办：
- [ ] 集成真实 API（等待 #102）
- [ ] 错误处理

阻塞：等待 Issue #102 完成
```

---

### 阶段 4：依赖协调

#### 4.1 Alice 完成后通知
```bash
# Alice 完成 #102
/pm:issue-sync 102 --complete

# 在 Slack/Discord 通知
"✅ Issue #102（登录 API）已完成，@bob 可以集成了"
```

#### 4.2 Bob 集成真实 API
```bash
cd ../epic-user-auth/  # Bob 的 worktree

# 拉取最新的 API 代码
git fetch origin epic/user-auth
git merge origin/epic/user-auth

# AI 帮助集成
# 你：帮我把 Mock API 替换为真实的登录 API（参考 Alice 的实现）

# AI 会：
# 1. 读取 Alice 的 API 代码
# 2. 更新前端调用
# 3. 测试集成
```

#### 4.3 Bob 完成任务
```bash
/pm:issue-sync 104 --complete
```

---

### 阶段 5：冲突解决

#### 场景：Alice 和 Bob 都修改了共享文件

**Alice 的任务**：更新 `src/types/user.ts`
```typescript
// Alice 添加
export interface User {
  id: string;
  username: string;
  email: string;
  role: 'admin' | 'user';  // Alice 添加
}
```

**Bob 的任务**：也更新 `src/types/user.ts`
```typescript
// Bob 添加
export interface User {
  id: string;
  username: string;
  email: string;
  avatar?: string;  // Bob 添加
}
```

#### 冲突检测

```bash
# Alice 先完成并推送
cd ../epic-user-auth-alice/
git push origin task/102

# Bob 稍后推送
cd ../epic-user-auth-bob/
git push origin task/104
```

**Git 拒绝**：
```
! [rejected]  task/104 -> task/104 (non-fast-forward)
```

#### 解决步骤

```bash
# Bob 拉取 Alice 的更改
git fetch origin main
git rebase origin/main

# Git 报告冲突
CONFLICT (content): Merge conflict in src/types/user.ts
```

Bob 编辑文件：
```typescript
// 合并双方的更改
export interface User {
  id: string;
  username: string;
  email: string;
  role: 'admin' | 'user';  // Alice 的更改
  avatar?: string;         // Bob 的更改
}
```

```bash
# 标记解决
git add src/types/user.ts
git rebase --continue

# 推送
git push origin task/104 --force-with-lease
```

#### 最佳实践：预防冲突

创建 `.claude/rules/file-ownership.md`：
```markdown
# 文件所有权

## 后端 (Alice)
- src/api/*
- src/services/*
- db/*

## 前端 (Bob)
- src/components/*
- src/pages/*
- src/hooks/*

## 共享文件（需要协调）
- src/types/* - 修改前在 Slack 通知
- src/config/* - 只读，需修改时创建 PR
- src/utils/* - 审查制
```

---

### 阶段 6：Code Review 流程

#### 6.1 Alice 完成任务后创建 PR
```bash
cd ../epic-user-auth-alice/
gh pr create \
  --title "feat: implement login API (#102)" \
  --body "$(cat <<EOF
## Summary
- Implement POST /api/auth/login
- Add JWT token generation
- Add session management

## Related Issues
Closes #102

## Test Plan
- [x] Unit tests pass
- [x] Integration tests pass
- [x] Manual testing with Postman

## Screenshots
N/A (backend API)

🤖 Generated with [Claude Code](https://claude.com/claude-code)
EOF
)" \
  --reviewer bob,charlie
```

#### 6.2 Bob Review
```bash
# Bob 查看 PR
gh pr view 23

# Bob 检出 PR 分支
gh pr checkout 23

# Bob 测试 API
npm run test:api

# Bob 批准
gh pr review 23 --approve --body "LGTM! API works well with frontend."
```

#### 6.3 合并
```bash
# Alice 或 Lead 合并
gh pr merge 23 --squash --delete-branch
```

---

## 🔄 团队同步机制

### 1. 每日站会（Standup）

```bash
# 所有成员运行
/pm:in-progress
```

**输出（团队视图）**：
```
🚧 进行中的任务：

@alice:
  #102: 登录 API - 80% 完成，今天完成
  #103: 注册 API - 刚开始

@bob:
  #104: 登录 UI - 等待 #102

@charlie:
  #105: CI/CD - 50% 完成

⚠️ 阻塞：
  #104 (Bob) 等待 #102 (Alice)
```

### 2. Epic 进度报告

```bash
# Lead 运行
/pm:epic-show user-auth
```

**输出**：
```
📊 Epic: user-auth

总体进度：3/5 (60%)

✅ 已完成：
  #101: 数据库 schema (@alice)

🚧 进行中：
  #102: 登录 API (@alice) - 80%
  #104: 登录 UI (@bob) - 40%
  #105: CI/CD (@charlie) - 50%

⏳ 待处理：
  #103: 注册 API (未分配)

🎯 本周目标：完成 #102, #104, #105
```

### 3. 冲突预警

创建脚本 `scripts/conflict-check.sh`：
```bash
#!/bin/bash

echo "=== 检查潜在冲突 ==="

# 检查所有进行中的任务修改的文件
for issue in $(gh issue list --label "in-progress" --json number -q '.[].number'); do
  assignee=$(gh issue view $issue --json assignees -q '.assignees[0].login')
  files=$(grep "files:" epics/*/$issue.md | cut -d: -f2-)

  echo "\n#$issue (@$assignee): $files"
done | sort

echo "\n⚠️ 检查重复文件"
```

运行：
```bash
bash scripts/conflict-check.sh
```

**输出**：
```
=== 检查潜在冲突 ===

#102 (@alice): ["src/api/auth.ts", "src/types/user.ts"]
#104 (@bob): ["src/components/Login.tsx", "src/types/user.ts"]

⚠️ 潜在冲突：src/types/user.ts 被 #102 和 #104 修改
建议：协调修改或串行执行
```

---

## 🎯 团队协作最佳实践

### 1. 清晰的任务边界

```markdown
# epics/user-auth/102.md (Alice)
---
files:
  - src/api/auth.ts
  - src/services/auth-service.ts
  - tests/api/auth.spec.ts
ownership: backend
---
```

```markdown
# epics/user-auth/104.md (Bob)
---
files:
  - src/components/Login.tsx
  - src/pages/LoginPage.tsx
  - tests/ui/login.spec.tsx
ownership: frontend
dependencies:
  - issue: 102
    type: api
---
```

### 2. 异步通信

**Slack Channel: `#epic-user-auth`**
```
Alice: 🚀 开始 #102 - 登录 API
Bob: 👍 收到，我先用 Mock 开发 UI
Alice: ✅ #102 完成！API 端点：POST /api/auth/login
Bob: 🎉 太好了，马上集成
Charlie: ⚠️ CI 配置需要更新环境变量，请查看 #105 的评论
```

### 3. 代码审查清单

创建 `.github/PULL_REQUEST_TEMPLATE.md`：
```markdown
## Checklist
- [ ] 代码遵循项目规范（`project-style-guide.md`）
- [ ] 所有测试通过
- [ ] 更新了相关文档
- [ ] 没有引入新的 lint 错误
- [ ] Acceptance Criteria 全部满足
- [ ] 手动测试通过

## Issue
Closes #

## CCPM Context
Epic:
Task File: epics/
```

### 4. 定期同步主分支

```bash
# 每天至少一次
git fetch origin main
git rebase origin/main

# 或在 worktree 中
cd ../epic-{name}/
git fetch origin main
git merge origin/main
```

---

## ⚠️ 常见问题

### Q1: 团队成员的任务进度看不到？
```bash
# 确保所有人定期运行
/pm:issue-sync <issue-id>

# Lead 可以查看 GitHub Issues
gh issue list --label "epic:user-auth" --json number,title,assignees,state
```

### Q2: 如何处理任务转交？
```bash
# Alice 无法继续 #102，转给 Bob
gh issue edit 102 --remove-assignee alice --add-assignee bob

# Bob 接手
/pm:issue-start 102
# AI 会读取 Alice 的进度并继续
```

### Q3: 多个 Epic 并行开发？
```bash
# 不同成员可以处理不同 Epic
Alice: /pm:epic-start user-auth
Bob: /pm:epic-start dashboard
Charlie: /pm:epic-start notifications

# 使用不同的 worktrees
../epic-user-auth/
../epic-dashboard/
../epic-notifications/
```

### Q4: 如何避免上下文冲突？
```bash
# 策略 1：只有 Lead 更新全局上下文
# 其他成员只读

# 策略 2：通过 PR 更新上下文
git checkout -b docs/update-context
# 编辑 .claude/context/
gh pr create --title "docs: update project context"
```

---

## 📚 相关文档

- [并行开发](./03-parallel-development.md)
- [冲突处理](./07-handling-conflicts.md)
- [GitHub 操作规范](../ccpm/rules/github-operations.md)
- [分支操作规范](../ccpm/rules/branch-operations.md)
