# 场景 1：从零开始创建新功能

## 📋 场景描述

你需要为项目添加一个全新的功能，从产品需求到代码实现的完整流程。

**示例**：为一个任务管理应用添加"团队协作"功能。

## 🎯 前置条件

- 项目已初始化 CCPM：`/pm:init` 已运行
- 已配置 GitHub CLI：`gh auth status` 显示已认证
- 已创建项目上下文：`/context:create` 已运行

## 📖 完整步骤

### 阶段 1：头脑风暴和需求文档（PRD）

#### 1.1 加载项目上下文
```bash
/context:prime
```

**目的**：让 AI 了解当前项目的架构、技术栈和规范。

**预期输出**：
```
✅ 已加载 9 个上下文文件
📁 项目：TaskFlow - 任务管理 SaaS
🛠️ 技术栈：React 18, Node.js 20, PostgreSQL
📖 架构：Clean Architecture + Repository Pattern
```

#### 1.2 创建 PRD
```bash
/pm:prd-new team-collaboration
```

**AI 会做什么**：
- 询问功能的核心目标和用户痛点
- 引导你定义成功指标
- 探讨技术约束和边界
- 生成结构化的 PRD 文档

**交互示例**：
```
AI: 这个功能要解决什么用户痛点？
你: 团队成员需要能够共享任务、评论和协作

AI: 核心用户故事有哪些？
你:
  - 作为团队成员，我想邀请其他人加入项目
  - 作为项目所有者，我想设置成员权限
  - 作为成员，我想实时看到其他人的更新

AI: 成功指标是什么？
你:
  - 团队创建率 > 40%
  - 协作任务占比 > 60%
  - 成员留存率 > 85%
```

**生成的 PRD**：`prds/team-collaboration.md`
```markdown
---
created: 2025-01-15T10:30:00Z
status: draft
priority: high
---

# PRD: 团队协作功能

## 问题陈述
当前应用只支持个人任务管理，无法满足团队协作需求...

## 用户故事
1. 作为团队成员，我想邀请其他人...
2. ...

## 成功指标
- 团队创建率 > 40%
- ...

## 技术约束
- 必须支持实时更新（WebSocket）
- 权限系统需要与现有认证集成
```

#### 1.3 审查和完善 PRD
```bash
# 如果需要修改
# 直接编辑 prds/team-collaboration.md

# 或者重新生成
/pm:prd-new team-collaboration --regenerate
```

---

### 阶段 2：技术规划（Epic）

#### 2.1 转换 PRD 为 Epic
```bash
/pm:prd-parse team-collaboration
```

**AI 会做什么**：
- 分析 PRD 的技术需求
- 设计数据库 schema
- 规划 API 端点
- 定义模块边界
- 识别依赖关系

**生成的 Epic**：`epics/team-collaboration/epic.md`
```markdown
---
prd: team-collaboration
created: 2025-01-15T11:00:00Z
status: planning
---

# Epic: 团队协作功能

## 架构决策

### 数据模型
- `teams` 表：团队基本信息
- `team_members` 表：成员关系和权限
- `team_invitations` 表：邀请管理

### API 设计
- POST /api/teams - 创建团队
- POST /api/teams/:id/members - 邀请成员
- GET /api/teams/:id/tasks - 获取团队任务

### 技术栈
- WebSocket (Socket.io) 用于实时更新
- Redis 用于会话和缓存
- PostgreSQL 事务确保权限一致性

## 风险评估
- 并发权限修改的竞态条件
- WebSocket 连接管理的复杂度
```

#### 2.2 审查架构设计
```bash
# 查看完整 epic
/pm:epic-show team-collaboration

# 如果需要调整架构
# 编辑 epics/team-collaboration/epic.md
```

---

### 阶段 3：任务分解和同步

#### 3.1 分解为任务并推送到 GitHub
```bash
/pm:epic-oneshot team-collaboration
```

**这个命令做什么**：
1. 将 epic 分解为多个可执行任务
2. 创建 GitHub Issues
3. 建立父子关系（使用 gh-sub-issue）
4. 添加标签和优先级

**生成的任务文件**：
```
epics/team-collaboration/
├── epic.md
├── 1234.md  (GitHub Issue #1234: 数据库 schema)
├── 1235.md  (GitHub Issue #1235: Team API)
├── 1236.md  (GitHub Issue #1236: Member API)
├── 1237.md  (GitHub Issue #1237: WebSocket 实时更新)
└── 1238.md  (GitHub Issue #1238: 前端 UI)
```

**GitHub 状态**：
```
Epic Issue #1233: 团队协作功能
  ├── #1234: 实现数据库 schema [task:backend]
  ├── #1235: 实现 Team API [task:backend]
  ├── #1236: 实现 Member API [task:backend]
  ├── #1237: 实现 WebSocket 实时更新 [task:realtime]
  └── #1238: 实现前端团队管理 UI [task:frontend]
```

**预期输出**：
```
✅ Epic 分解完成

📊 生成的任务：
  - 5 个任务
  - 3 个后端任务
  - 1 个实时通信任务
  - 1 个前端任务

🔗 GitHub 同步：
  ✓ 创建 Epic Issue #1233
  ✓ 创建 5 个子 Issues (#1234-#1238)
  ✓ 设置父子关系
  ✓ 添加标签：epic:team-collaboration

📋 下一步：
  运行 /pm:next 获取第一个任务
```

---

### 阶段 4：执行任务

#### 4.1 查找优先任务
```bash
/pm:next
```

**输出**：
```
🎯 下一个推荐任务：

Issue #1234: 实现数据库 schema
Priority: high
Epic: team-collaboration
Files: db/migrations/, db/schema.sql

Acceptance Criteria:
- [ ] 创建 teams 表
- [ ] 创建 team_members 表
- [ ] 添加外键约束
- [ ] 编写迁移脚本

启动命令：
  /pm:issue-start 1234
```

#### 4.2 启动任务
```bash
/pm:issue-start 1234
```

**这个命令做什么**：
1. 分析任务的工作流（如果需要）
2. 创建或切换到 worktree
3. 启动专用代理执行任务
4. 在 GitHub 上标记为 `in-progress`

**预期输出**：
```
🔍 分析 Issue #1234...
📋 识别 2 个工作流：
  - 流 A：数据库 schema 设计
  - 流 B：迁移脚本编写

🌲 Worktree 设置：
  ✓ 创建 worktree: ../epic-team-collaboration/
  ✓ 创建分支: epic/team-collaboration

🤖 启动代理：
  ✓ 代理 1：处理流 A
  ✓ 代理 2：处理流 B

📍 进度追踪：
  epics/team-collaboration/updates/1234/

监控命令：
  /pm:issue-sync 1234
```

#### 4.3 监控进度
```bash
# 查看代理输出
# 代理会在 epics/team-collaboration/updates/1234/ 更新进度

# 同步状态到 GitHub
/pm:issue-sync 1234
```

**代理完成后的输出**：
```
✅ Issue #1234 完成

📝 完成的工作：
  - 创建了 3 个数据库表
  - 添加了外键约束
  - 编写了 up/down 迁移脚本
  - 测试了迁移流程

📂 修改的文件：
  - db/migrations/20250115_create_teams.sql
  - db/schema/teams.sql
  - db/schema/team_members.sql

✅ Acceptance Criteria：
  - [x] 创建 teams 表
  - [x] 创建 team_members 表
  - [x] 添加外键约束
  - [x] 编写迁移脚本

🔄 Git 状态：
  - 4 个提交已创建
  - 分支：epic/team-collaboration
  - 无冲突

已推送更新到 GitHub Issue #1234
```

#### 4.4 继续下一个任务
```bash
/pm:next
# → 获取 Issue #1235

/pm:issue-start 1235
# → 启动下一个任务
```

---

### 阶段 5：并行执行（可选）

如果某些任务可以并行执行：

```bash
# 查看 epic 状态
/pm:epic-show team-collaboration

# 如果任务标记为 parallel: true
# 可以同时启动多个任务

# 在不同的 Claude 会话中：
Session 1: /pm:issue-start 1235  # Backend API
Session 2: /pm:issue-start 1238  # Frontend UI
```

---

### 阶段 6：合并和部署

#### 6.1 检查 Epic 完成状态
```bash
/pm:epic-show team-collaboration
```

**输出**：
```
📊 Epic: team-collaboration

状态：4/5 任务完成

✅ #1234: 数据库 schema - 已完成
✅ #1235: Team API - 已完成
✅ #1236: Member API - 已完成
🚧 #1237: WebSocket 实时更新 - 进行中
⏳ #1238: 前端 UI - 待处理
```

#### 6.2 所有任务完成后合并
```bash
/pm:epic-merge team-collaboration
```

**这个命令做什么**：
1. 验证所有任务已完成
2. 运行测试
3. 合并 worktree 到 main
4. 创建 PR（如果需要）
5. 清理 worktree

---

### 阶段 7：更新项目上下文

```bash
/context:update
```

**这个命令做什么**：
- 更新 `progress.md`：记录新完成的功能
- 更新 `tech-context.md`：如果添加了新依赖（Socket.io, Redis）
- 更新 `project-overview.md`：添加团队协作功能到功能列表

---

## 🎯 完整命令序列总结

```bash
# 1. 准备
/context:prime

# 2. 需求
/pm:prd-new team-collaboration
# (交互式头脑风暴)

# 3. 设计
/pm:prd-parse team-collaboration

# 4. 分解和同步
/pm:epic-oneshot team-collaboration

# 5. 执行
/pm:next
/pm:issue-start 1234
/pm:issue-sync 1234

# 重复步骤 5 直到所有任务完成

# 6. 合并
/pm:epic-merge team-collaboration

# 7. 更新上下文
/context:update
```

---

## ⚠️ 常见问题

### Q1: PRD 生成后发现需求遗漏怎么办？
```bash
# 直接编辑 PRD 文件
edit prds/team-collaboration.md

# 或者重新解析
/pm:prd-parse team-collaboration
```

### Q2: Epic 架构设计需要调整？
```bash
# 编辑 epic 文件
edit epics/team-collaboration/epic.md

# 如果已经分解了任务，需要手动调整任务文件
```

### Q3: 任务执行中发现需要额外工作？
```bash
# 在 GitHub Issue 中添加评论说明
gh issue comment 1234 --body "需要额外添加索引优化"

# 或者创建新的子任务
gh issue create --title "优化数据库索引" --body "..." --label "task:backend"
```

### Q4: 如何暂停和恢复工作？
```bash
# 暂停前
/pm:issue-sync 1234           # 推送当前进度
/context:update               # 更新上下文

# 恢复时
/context:prime                # 加载上下文
/pm:in-progress               # 查看进行中的任务
/pm:issue-start 1234          # 继续工作
```

---

## 📚 相关文档

- [PRD 最佳实践](../doc/PRD_BEST_PRACTICES.md)
- [Epic 设计指南](../doc/EPIC_DESIGN.md)
- [并行执行](./03-parallel-development.md)
- [上下文管理](./04-context-management.md)
