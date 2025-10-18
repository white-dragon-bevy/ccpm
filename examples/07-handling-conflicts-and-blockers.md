# 场景 7：处理冲突和阻塞

## 📋 场景描述

在开发过程中遇到各种问题：代码冲突、依赖阻塞、技术难题、范围变更等。

## 🎯 场景分类

- **类型 A**：Git 合并冲突
- **类型 B**：依赖阻塞
- **类型 C**：技术难题/Bug
- **类型 D**：需求变更
- **类型 E**：资源不足

---

## 类型 A：Git 合并冲突

### 场景 A1：两人修改同一文件

**背景**：
- Alice 实现 Issue #101：添加用户角色
- Bob 实现 Issue #102：添加用户头像
- 两人都修改了 `src/models/user.ts`

#### Alice 的更改
```typescript
// src/models/user.ts
export interface User {
  id: string;
  username: string;
  email: string;
  role: 'admin' | 'user' | 'guest';  // Alice 添加
  createdAt: Date;
}
```

#### Bob 的更改
```typescript
// src/models/user.ts
export interface User {
  id: string;
  username: string;
  email: string;
  avatar: {                  // Bob 添加
    url: string;
    thumbnail: string;
  };
  createdAt: Date;
}
```

#### 冲突发生

```bash
# Alice 先推送
cd ../epic-user-auth-alice/
git push origin task/101
# ✅ 成功

# Bob 稍后推送
cd ../epic-user-auth-bob/
git push origin task/102
# ❌ 失败：non-fast-forward
```

#### 解决步骤

**步骤 1：Bob 拉取 Alice 的更改**
```bash
git fetch origin main
git rebase origin/main
```

**Git 输出**：
```
CONFLICT (content): Merge conflict in src/models/user.ts
Automatic merge failed; fix conflicts and then commit the result.
```

**步骤 2：查看冲突**
```bash
cat src/models/user.ts
```

**文件内容**：
```typescript
export interface User {
  id: string;
  username: string;
  email: string;
<<<<<<< HEAD (Bob 的更改)
  avatar: {
    url: string;
    thumbnail: string;
  };
=======
  role: 'admin' | 'user' | 'guest';
>>>>>>> origin/main (Alice 的更改)
  createdAt: Date;
}
```

**步骤 3：手动解决冲突**
```typescript
// Bob 合并双方的更改
export interface User {
  id: string;
  username: string;
  email: string;
  role: 'admin' | 'user' | 'guest';  // Alice 的更改
  avatar?: {                         // Bob 的更改（改为可选）
    url: string;
    thumbnail: string;
  };
  createdAt: Date;
}
```

**步骤 4：完成 rebase**
```bash
# 标记为已解决
git add src/models/user.ts

# 继续 rebase
git rebase --continue

# 强制推送（使用 --force-with-lease 更安全）
git push origin task/102 --force-with-lease
```

**步骤 5：通知团队**
```bash
# 在 GitHub Issue 评论
gh issue comment 102 --body "✅ 已解决与 #101 的冲突，合并了用户角色和头像功能"

# 在 Slack 通知
"⚠️ #102 与 #101 有冲突，已解决并推送"
```

---

### 场景 A2：worktree 之间的冲突

**背景**：
同一个开发者在两个 worktrees 中修改了相同的文件

#### 场景
```bash
# Worktree 1：实现功能 A
cd ../epic-payments-stripe/
# 修改 src/payments/types.ts

# Worktree 2：实现功能 B
cd ../epic-payments-paypal/
# 也修改 src/payments/types.ts
```

#### 预防策略

**创建协调文件** `epics/payments/COORDINATION.md`：
```markdown
# 并行工作协调

## 共享文件锁定机制
当你需要修改共享文件时：

1. 在此文件添加锁定标记
2. 完成后释放锁定
3. 其他人等待锁定释放

## 当前锁定
- `src/payments/types.ts` - 被 worktree `epic-payments-stripe` 锁定
  - 锁定者：@alice
  - 预计释放：2025-01-15 15:00
  - 原因：添加 Stripe 支付类型
```

**使用方式**：
```bash
# 在修改共享文件前检查
cat epics/payments/COORDINATION.md

# 如果文件被锁定，等待或协调
```

---

## 类型 B：依赖阻塞

### 场景 B1：任务依赖未完成

**背景**：
- Issue #104（前端 UI）依赖 Issue #102（后端 API）
- Alice 的 #102 进度延迟
- Bob 无法推进 #104

#### 识别阻塞

```bash
# Bob 运行
/pm:issue-analyze 104
```

**输出**：
```
⚠️ 依赖检查

Issue #104 依赖以下任务：
  - #102: 登录 API [in-progress, 延迟 2 天]

建议：
  1. 使用 Mock API 先开发 UI
  2. 联系 @alice 了解进度
  3. 考虑帮助 Alice 完成 #102
```

#### 解决方案 1：Mock 数据并行开发

```bash
/pm:issue-start 104 --use-mock
```

**AI 会做什么**：
```typescript
// 创建 Mock API
// src/api/auth.mock.ts
export const mockAuthAPI = {
  login: async (credentials: LoginCredentials) => {
    // 模拟延迟
    await sleep(500);

    // 返回 Mock 数据
    return {
      user: {
        id: 'mock-1',
        username: credentials.username,
        email: 'mock@example.com',
        role: 'user',
      },
      token: 'mock-jwt-token',
    };
  },
};

// 在开发环境使用 Mock
const authAPI = process.env.USE_MOCK_API
  ? mockAuthAPI
  : realAuthAPI;
```

Bob 可以继续开发 UI，等 Alice 完成后切换到真实 API。

#### 解决方案 2：协助完成依赖

```bash
# Bob 询问 Alice
"Hey @alice，#102 还需要什么帮助？我可以协助完成吗？"

# 如果 Alice 同意
cd ../epic-user-auth-alice/
# Bob 接手部分工作
```

#### 解决方案 3：调整优先级

```bash
# Bob 先做其他任务
/pm:next --skip 104

# 返回不依赖 #102 的任务
Issue #106: 用户设置页面 UI
```

#### 标记阻塞状态

```bash
# 在 GitHub 上标记
gh issue edit 104 --add-label "blocked"
gh issue comment 104 --body "⚠️ 阻塞：等待 #102 完成"

# 在任务文件中记录
```

编辑 `epics/user-auth/104.md`：
```markdown
---
status: blocked
blocked_by: 102
blocked_since: 2025-01-15T10:00:00Z
---

## 阻塞信息
任务 #104 被 #102 阻塞。

阻塞原因：需要真实的登录 API 进行集成测试

临时方案：使用 Mock API 开发 UI

预计解除：2025-01-16（Alice 承诺完成日期）
```

---

### 场景 B2：技术依赖缺失

**背景**：
- Issue #107：实现实时通知
- 需要 WebSocket 服务器，但基础设施未搭建

#### 识别问题

```bash
/pm:issue-start 107
```

**AI 输出**：
```
⚠️ 前置条件检查失败

任务 #107 需要以下基础设施：
  - WebSocket 服务器（未找到）
  - Redis 连接（未配置）

建议：
  1. 创建基础设施任务 #108
  2. 等待基础设施就绪
  3. 或者先实现轮询方案作为临时方案
```

#### 解决方案

**创建新的基础设施任务**：
```bash
gh issue create \
  --title "搭建 WebSocket 服务器基础设施" \
  --body "为实现实时通知，需要搭建 WebSocket 服务器和 Redis" \
  --label "infrastructure,priority:high" \
  --assignee charlie  # DevOps 负责
```

**调整任务优先级**：
```bash
# #107 降低优先级，等待 #108
gh issue edit 107 --remove-label "priority:high" --add-label "priority:medium,blocked"

# #108 提升优先级
gh issue edit 108 --add-label "priority:high"
```

---

## 类型 C：技术难题/Bug

### 场景 C1：实现中遇到技术难题

**背景**：
- Issue #109：优化数据库查询性能
- 实现中发现 N+1 查询问题比预期复杂

#### 记录问题

```bash
# 在 Issue 中记录
gh issue comment 109 --body "$(cat <<EOF
## 遇到技术难题

### 问题描述
发现 N+1 查询不仅存在于用户查询，还涉及多层关联：
- Users → Teams → Projects → Tasks

简单的 eager loading 无法解决。

### 尝试的方案
1. ✅ 使用 DataLoader - 部分有效
2. ❌ 添加 JOIN - 查询太复杂，性能反而下降
3. ⏳ 考虑使用缓存层

### 需要的帮助
- 数据库设计建议
- 是否考虑引入 GraphQL DataLoader
- 估计需要额外 2-3 天

### 影响
- 原计划 1 天完成，现在需要 3-4 天
- 可能影响 Sprint 进度
EOF
)"
```

#### 请求帮助

**Slack 消息**：
```
@team-backend 遇到技术难题，需要建议

问题：N+1 查询优化比预期复杂（见 #109 评论）
需要：数据库设计或架构方面的建议
时间：可能需要额外 2-3 天
```

#### 临时方案

```bash
# 如果问题阻塞其他任务
# 先实现部分优化，允许其他任务继续
```

**在任务文件中记录**：
```markdown
---
status: in_progress
complexity: higher_than_expected
estimated_completion: 2025-01-18  # 延后
---

## 技术债务
完整的 N+1 查询优化需要更多时间。

当前实现：
- ✅ 用户查询优化（完成）
- ✅ 团队查询优化（完成）
- 🚧 项目和任务查询（进行中，复杂度高）

后续任务：
- 创建 Issue #110 专门处理深层关联优化
```

---

### 场景 C2：Bug 修复引入新问题

**背景**：
- 修复 Issue #111（登录 Bug）
- 修复后发现破坏了注册功能

#### 回滚策略

```bash
# 查看最近的提交
git log --oneline -5

# 回滚到修复前
git revert abc123  # 修复登录的提交

# 或使用 reset（如果未推送）
git reset --hard HEAD~1
```

#### 重新分析

```bash
# 与 AI 讨论
# 你：修复登录 Bug 后注册功能坏了，可能是什么原因？

# AI 分析根因
# AI：检查是否影响了共享的认证逻辑...
```

#### 创建新的 Issue 追踪

```bash
gh issue create \
  --title "修复登录 Bug 时保持注册功能正常" \
  --body "原 Issue #111 的修复引入了回归，需要更仔细的实现" \
  --label "bug,priority:high" \
  --assignee @me
```

---

## 类型 D：需求变更

### 场景 D1：开发中需求变化

**背景**：
- Issue #112：实现用户搜索
- 开发到一半，产品经理要求添加高级过滤

#### 评估影响

```bash
# 与 AI 讨论
# 你：需求变了，现在需要高级过滤（按角色、部门、注册日期）

# AI：让我评估影响...

# AI 输出：
影响评估：
- 工作量：从 2 天增加到 4 天
- 需要修改：
  - 数据库查询（新增索引）
  - API 参数（扩展过滤器）
  - 前端 UI（添加过滤组件）
- 依赖：需要 UI 设计（当前没有）

建议：
1. 完成基本搜索（原需求）
2. 创建新 Issue #113 处理高级过滤
```

#### 与产品沟通

```
你：@pm 高级过滤会增加 2 天工作量，是否可以拆分？

PM：好的，基本搜索先上线，高级过滤下个 Sprint

你：👍 我会创建新的 Issue 追踪
```

#### 调整计划

```bash
# 完成原任务
/pm:issue-sync 112 --complete

# 创建新任务
gh issue create \
  --title "用户搜索：添加高级过滤" \
  --body "在基本搜索基础上添加：角色、部门、日期过滤" \
  --label "enhancement,backlog" \
  --milestone "Sprint-4"
```

---

### 场景 D2：需求范围蔓延

**背景**：
- Issue #114：实现简单的文件上传
- 开发中不断添加需求：压缩、预览、批量上传、拖拽...

#### 识别范围蔓延

**原 Acceptance Criteria**：
```markdown
- [ ] 用户可以上传单个文件
- [ ] 支持常见格式（jpg, png, pdf）
- [ ] 文件大小限制 5MB
```

**膨胀后的需求**：
```markdown
- [ ] 用户可以上传单个文件
- [ ] 支持常见格式（jpg, png, pdf）
- [ ] 文件大小限制 5MB
- [ ] 图片自动压缩 ⬅️ 新增
- [ ] 上传前预览 ⬅️ 新增
- [ ] 支持批量上传 ⬅️ 新增
- [ ] 拖拽上传 ⬅️ 新增
- [ ] 显示上传进度条 ⬅️ 新增
```

#### 控制范围

```bash
# 与 PM 沟通
gh issue comment 114 --body "$(cat <<EOF
⚠️ 范围蔓延警告

原计划：2 天完成基本上传
当前需求：5 天（新增 4 个功能）

建议拆分：
- #114: 基本文件上传（原需求）✅
- #115: 图片压缩和预览（新 Issue）
- #116: 批量和拖拽上传（新 Issue）
- #117: 进度条和 UX 优化（新 Issue）

请确认是否接受拆分方案。
EOF
)"
```

---

## 类型 E：资源不足

### 场景 E1：时间不够

**背景**：
- Sprint 还剩 2 天
- 未完成任务：#118, #119, #120（各需 2 天）

#### 优先级排序

```bash
/pm:epic-show current-sprint
```

**输出**：
```
⚠️ Sprint 容量不足

剩余时间：2 天
未完成任务：
  #118: 用户权限管理 [priority:high, 2 天]
  #119: 导出功能 [priority:medium, 2 天]
  #120: UI 优化 [priority:low, 2 天]

建议：
1. 完成 #118（高优先级）
2. #119 和 #120 移到下个 Sprint
```

#### 调整计划

```bash
# 移动到下个 Sprint
gh issue edit 119 --milestone "Sprint-4"
gh issue edit 120 --milestone "Sprint-4"

# 专注完成高优先级
/pm:issue-start 118
```

---

## 🎯 冲突和阻塞处理清单

### 🔍 识别阶段

- [ ] 明确问题类型（冲突/阻塞/技术/需求/资源）
- [ ] 评估影响范围和严重程度
- [ ] 记录在 GitHub Issue 评论中
- [ ] 通知相关人员

### 🛠️ 解决阶段

- [ ] 选择合适的解决策略
- [ ] 实施解决方案
- [ ] 测试验证
- [ ] 更新文档和任务状态

### 📝 总结阶段

- [ ] 记录解决过程和经验
- [ ] 更新团队规范（如有必要）
- [ ] 同步进度到 GitHub
- [ ] 通知团队解决结果

---

## 📚 相关文档

- [并行开发](./03-parallel-development.md)
- [团队协作](./06-team-collaboration.md)
- [Worktree 操作](../ccpm/rules/worktree-operations.md)
- [代理协调](../ccpm/rules/agent-coordination.md)
