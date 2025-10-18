# 场景 3：并行开发多个任务

## 📋 场景描述

你需要同时推进多个独立的任务，最大化开发效率。这些任务修改不同的文件，没有冲突风险。

**示例**：同时开发前端 UI、后端 API 和数据库 schema。

## 🎯 前置条件

- Epic 已分解为多个任务
- 任务之间文件无冲突
- 任务已标记 `parallel: true`

## 📖 并行策略

### 策略 1：单任务多工作流（推荐）

适用于：一个 Issue 可以分解为多个独立工作流

#### 示例场景
Issue #1234：实现用户个人资料页面
- 流 A：后端 API（`src/api/profile.ts`）
- 流 B：前端组件（`src/components/Profile.tsx`）
- 流 C：数据库迁移（`db/migrations/`）
- 流 D：单元测试（`tests/`）

#### 执行步骤

```bash
# 1. 分析识别并行流
/pm:issue-analyze 1234
```

**AI 输出**：
```markdown
## 工作流分析

### 流 A：后端 API
- 文件：src/api/profile.ts, src/routes/profile.ts
- 依赖：无
- 可立即开始：✓

### 流 B：前端组件
- 文件：src/components/Profile.tsx, src/pages/ProfilePage.tsx
- 依赖：无（可使用 mock API）
- 可立即开始：✓

### 流 C：数据库迁移
- 文件：db/migrations/20250115_profile.sql
- 依赖：无
- 可立即开始：✓

### 流 D：测试
- 文件：tests/api/profile.spec.ts, tests/ui/profile.spec.ts
- 依赖：流 A 和流 B（部分依赖）
- 建议：后启动

## 并行策略
同时启动流 A、B、C（3 个代理）
流 D 等待 A、B 完成后启动
```

```bash
# 2. 启动并行执行
/pm:issue-start 1234
```

**输出**：
```
🤖 启动 3 个并行代理：

代理 1 (流 A)：后端 API
  - 文件：src/api/profile.ts
  - 状态：运行中 🟢

代理 2 (流 B)：前端组件
  - 文件：src/components/Profile.tsx
  - 状态：运行中 🟢

代理 3 (流 C)：数据库迁移
  - 文件：db/migrations/
  - 状态：运行中 🟢

代理 4 (流 D)：测试
  - 状态：等待依赖 ⏳

进度追踪：
  epics/user-features/updates/1234/
```

#### 监控进度

```bash
# 实时查看进度文件
cat epics/user-features/updates/1234/stream-1.md
cat epics/user-features/updates/1234/stream-2.md
cat epics/user-features/updates/1234/stream-3.md
```

**stream-1.md 示例**：
```markdown
---
stream: backend-api
status: in_progress
started: 2025-01-15T10:00:00Z
---

# 流 A：后端 API

## 进度
- [x] 创建 ProfileController
- [x] 实现 GET /api/profile/:id
- [x] 实现 PUT /api/profile/:id
- [ ] 添加权限验证

## 提交
- abc123: Add ProfileController
- def456: Implement GET endpoint
```

#### 同步到 GitHub

```bash
# 推送合并进度
/pm:issue-sync 1234
```

**GitHub Issue #1234 更新**：
```
[Bot Comment]

## 并行执行进度更新

### 已完成的流
✅ 流 A：后端 API (3/4 任务完成)
✅ 流 B：前端组件 (4/5 任务完成)
✅ 流 C：数据库迁移 (2/2 任务完成)
🚧 流 D：测试 (等待依赖)

### 修改的文件
- src/api/profile.ts
- src/routes/profile.ts
- src/components/Profile.tsx
- db/migrations/20250115_profile.sql

### 下一步
等待流 A 和 B 完成后启动测试流
```

---

### 策略 2：多任务并行（团队协作）

适用于：不同的人或 AI 会话处理不同的任务

#### 示例场景
Epic: 用户认证系统
- Issue #1001：OAuth2 登录（Alice 负责）
- Issue #1002：邮箱验证（Bob 负责）
- Issue #1003：密码重置（你负责）

#### 前提条件检查

```bash
# 查看 epic 任务列表
/pm:epic-show user-auth
```

**输出**：
```
Epic: user-auth

任务列表：
  #1001: OAuth2 登录 [parallel: true] [assignee: alice]
  #1002: 邮箱验证 [parallel: true] [assignee: bob]
  #1003: 密码重置 [parallel: true] [unassigned]

冲突检测：
  ✓ 无文件冲突
  ✓ 所有任务可并行执行
```

#### 协调机制

**在主仓库创建协调文件**：
```bash
touch epics/user-auth/COORDINATION.md
```

编辑 `COORDINATION.md`：
```markdown
# 并行协调

## 任务分配
- #1001: OAuth2 → @alice → `src/auth/oauth.ts`
- #1002: 邮箱验证 → @bob → `src/auth/email.ts`
- #1003: 密码重置 → @you → `src/auth/password.ts`

## 共享资源
- `src/auth/types.ts` - 类型定义（只读，修改需通知）
- `db/schema.sql` - Schema（修改需协调）

## 冲突规则
1. 修改共享文件前在此文档添加计划
2. 提交后立即通知其他人
3. 定期同步 main 分支
```

#### 你的执行流程

```bash
# 1. 创建你的 worktree
cd project/
git worktree add ../epic-user-auth-pw -b task/password-reset

# 2. 进入 worktree
cd ../epic-user-auth-pw/

# 3. 启动你的任务
/pm:issue-start 1003
```

#### Alice 的执行流程（同时进行）

```bash
# 在另一个 worktree
cd project/
git worktree add ../epic-user-auth-oauth -b task/oauth2

cd ../epic-user-auth-oauth/
/pm:issue-start 1001
```

#### Bob 的执行流程（同时进行）

```bash
# 在第三个 worktree
cd project/
git worktree add ../epic-user-auth-email -b task/email-verification

cd ../epic-user-auth-email/
/pm:issue-start 1002
```

#### 同步和合并

```bash
# 每个人完成后
/pm:issue-sync <issue-id>

# 在主仓库按顺序合并
cd project/
git checkout main

# 合并第一个完成的任务
git merge task/password-reset
git push

# 其他人拉取更新
cd ../epic-user-auth-oauth/
git fetch origin main
git rebase origin/main

# 继续合并
cd project/
git merge task/oauth2
git merge task/email-verification
```

---

### 策略 3：使用 Git Worktrees 隔离

适用于：希望完全隔离的并行开发

#### 创建多个 Worktrees

```bash
# 主仓库
cd project/

# Epic 的主 worktree
git worktree add ../epic-payments -b epic/payments

# 为每个并行任务创建子 worktree
git worktree add ../epic-payments-stripe -b task/payments-stripe
git worktree add ../epic-payments-paypal -b task/payments-paypal
git worktree add ../epic-payments-ui -b task/payments-ui

# 查看 worktrees
git worktree list
```

**输出**：
```
/d/projects/project           3c8e0e7 [main]
/d/epic-payments              a1b2c3d [epic/payments]
/d/epic-payments-stripe       a1b2c3d [task/payments-stripe]
/d/epic-payments-paypal       a1b2c3d [task/payments-paypal]
/d/epic-payments-ui           a1b2c3d [task/payments-ui]
```

#### 在不同 Worktrees 中工作

**Terminal 1**：
```bash
cd ../epic-payments-stripe/
/pm:issue-start 2001  # Stripe 集成
```

**Terminal 2**：
```bash
cd ../epic-payments-paypal/
/pm:issue-start 2002  # PayPal 集成
```

**Terminal 3**：
```bash
cd ../epic-payments-ui/
/pm:issue-start 2003  # 支付 UI
```

#### 合并策略

```bash
# 方案 A：逐个合并到 epic 分支
cd ../epic-payments/
git merge task/payments-stripe
git merge task/payments-paypal
git merge task/payments-ui

# 方案 B：直接合并到 main
cd project/
git checkout main
git merge task/payments-stripe
# 处理冲突（如果有）
git merge task/payments-paypal
git merge task/payments-ui

# 清理 worktrees
git worktree remove ../epic-payments-stripe
git worktree remove ../epic-payments-paypal
git worktree remove ../epic-payments-ui
```

---

## 🔍 并行冲突检测

### 自动冲突检测

在 epic 分解时，CCPM 会检测潜在冲突：

```bash
/pm:epic-decompose payments
```

**AI 分析**：
```markdown
## 任务并行性分析

### ✅ 可并行任务组
组 1（无冲突）：
  - #2001: Stripe 集成 → src/payments/stripe/
  - #2002: PayPal 集成 → src/payments/paypal/
  - #2003: 前端 UI → src/components/Payment.tsx

### ⚠️ 串行任务
任务 #2004: 支付配置必须先完成
  原因：其他任务依赖 src/config/payments.ts

### ❌ 潜在冲突
任务 #2001 和 #2005 都修改 src/payments/types.ts
  建议：串行执行或协调修改
```

### 手动冲突检查

```bash
# 列出任务修改的文件
for task in epics/payments/*.md; do
  echo "Task: $task"
  grep "^files:" $task
done
```

**输出**：
```
Task: epics/payments/2001.md
files: ["src/payments/stripe/", "src/payments/types.ts"]

Task: epics/payments/2002.md
files: ["src/payments/paypal/"]

Task: epics/payments/2005.md
files: ["src/payments/types.ts", "src/payments/gateway.ts"]

⚠️ 冲突：2001 和 2005 都修改 types.ts
```

---

## 🎯 并行开发最佳实践

### 1. 明确文件所有权

```markdown
# epics/payments/FILE_OWNERSHIP.md

## 文件分配
- src/payments/stripe/* → Task #2001
- src/payments/paypal/* → Task #2002
- src/components/Payment.tsx → Task #2003
- src/config/payments.ts → 共享（只读）

## 共享文件规则
修改共享文件需要：
1. 在 Slack/Discord 通知团队
2. 等待确认无其他人同时修改
3. 提交后立即通知
```

### 2. 定期同步 main

```bash
# 每个 worktree 每天至少一次
cd ../epic-payments-stripe/
git fetch origin main
git rebase origin/main

# 解决冲突后继续
git rebase --continue
```

### 3. 小步提交

```bash
# ✅ 好：频繁的小提交
git commit -m "Issue #2001: Add Stripe SDK initialization"
git commit -m "Issue #2001: Implement payment intent creation"
git commit -m "Issue #2001: Add webhook handler"

# ❌ 坏：大批量提交
git commit -m "Issue #2001: Complete Stripe integration"
```

### 4. 通信渠道

建立实时通信：
```bash
# Slack/Discord channel
#epic-payments-coordination

消息格式：
- "🚀 开始 Task #2001 - Stripe"
- "✅ 完成 Task #2001 - Stripe - 已推送"
- "⚠️ 需要修改共享文件 types.ts - 请确认"
```

---

## 🎯 完整命令序列

**单任务多流（AI 自动并行）**：
```bash
/pm:issue-analyze 1234   # 分析工作流
/pm:issue-start 1234     # 自动启动并行代理
/pm:issue-sync 1234      # 同步进度
```

**多任务并行（团队协作）**：
```bash
# 每个成员
git worktree add ../epic-{name}-{task} -b task/{task}
cd ../epic-{name}-{task}/
/pm:issue-start {issue-id}
/pm:issue-sync {issue-id}

# 协调者合并
cd project/
git merge task/{task1}
git merge task/{task2}
```

---

## ⚠️ 常见问题

### Q1: 如何判断任务是否可以并行？
```bash
# 检查文件重叠
grep "files:" epics/{epic}/task1.md
grep "files:" epics/{epic}/task2.md

# 如果没有重叠 → 可并行
# 如果有重叠 → 需要协调或串行
```

### Q2: 并行任务出现冲突怎么办？
```bash
# 暂停一个任务
cd ../worktree-task1/
git stash

# 等另一个完成并合并
cd project/
git merge task2

# 恢复并 rebase
cd ../worktree-task1/
git stash pop
git rebase main
```

### Q3: 如何追踪所有并行任务的进度？
```bash
# 方式 1：CCPM 命令
/pm:epic-show {epic-name}

# 方式 2：GitHub
gh issue list --label "epic:{name}" --json number,title,state

# 方式 3：查看 worktrees
git worktree list
```

### Q4: 并行开发时测试怎么办？
```bash
# 方案 A：每个任务独立测试
cd ../worktree-task1/
npm test -- src/payments/stripe.spec.ts

# 方案 B：在主仓库集成测试
cd project/
git merge task1
git merge task2
npm test  # 运行完整测试套件
```

---

## 📚 相关文档

- [Worktree 操作规范](../ccpm/rules/worktree-operations.md)
- [代理协调](../ccpm/rules/agent-coordination.md)
- [冲突处理](./07-handling-conflicts.md)
- [团队协作](./06-team-collaboration.md)
