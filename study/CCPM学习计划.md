# CCPM 项目学习计划

> 创建时间: 2025-10-17
> 学习目标: 系统掌握 Claude Code PM 项目管理系统

---

## 📚 学习路径概览

```mermaid
graph LR
    A[阶段1: 核心文档] --> B[阶段2: 命令系统]
    B --> C[阶段3: 代理系统]
    C --> D[阶段4: 实践PRD]
    D --> E[阶段5: GitHub集成]
    E --> F[阶段6: 规则系统]
    F --> G[阶段7: 完整周期]
```

---

## 🎯 阶段 1: 阅读核心文档,理解项目理念和工作流程

### 学习目标
建立对项目的整体认知

### 必读文档

#### 1. README.md - 核心理念和工作流
**重点关注**:
- "No Vibe Coding" 原则: 每行代码必须追溯到规范
- 5 阶段工作流: 头脑风暴 → 文档 → 计划 → 执行 → 追踪
- 为什么使用 GitHub Issues 作为单一事实来源

**核心概念**:
```
PRD (产品需求) → Epic (技术规划) → Tasks (任务分解) → Issues (GitHub) → Code (实现)
```

**工作流示例**:
```bash
/pm:prd-new memory-system        # 创建 PRD
/pm:prd-parse memory-system      # 转换为 Epic
/pm:epic-oneshot memory-system   # 分解并同步到 GitHub
/pm:issue-start 1235             # 开始执行
```

#### 2. LOCAL_MODE.md - 本地工作模式
**学习重点**:
- 如何在不依赖 GitHub 的情况下使用系统
- 文件结构: `.claude/prds/`, `.claude/epics/`
- 本地任务管理: 手动更新 frontmatter status

**本地文件结构**:
```
.claude/
├── prds/user-auth.md              # PRD 文档
├── epics/user-auth/
│   ├── epic.md                    # 技术规划
│   ├── 001.md                     # 任务1: 数据库设计
│   ├── 002.md                     # 任务2: API 端点
│   └── 003.md                     # 任务3: UI 组件
```

#### 3. CLAUDE.md - 快速参考指南
**用途**: 给 Claude Code 实例的操作指南

### 思考问题
- [ ] CCPM 与 Jira/Trello 等传统工具的核心区别是什么?
- [ ] PRD → Epic → Task → Issue 的追溯链如何保证代码质量?
- [ ] 为什么要用多个 AI 代理并行工作,而不是单线程开发?
- [ ] "No Vibe Coding" 如何避免需求漂移?

### 完成标准
✅ 能用自己的话解释 "No Vibe Coding" 原则
✅ 理解 5 阶段工作流的每个环节
✅ 知道何时使用本地模式 vs GitHub 模式

---

## 🏗️ 阶段 2: 理解命令系统架构和实现机制

### 学习目标
掌握命令系统的设计模式和实现方式

### 命令系统架构

#### 命令文件格式
```markdown
---
allowed-tools: Read, Write, Bash(gh:*)
---

# 命令说明
...实际的命令指令...

!bash ccpm/scripts/pm/some-script.sh
```

#### 命令分类
```bash
ccpm/commands/
├── pm/           # 项目管理命令 (epic, issue, prd)
├── context/      # 上下文管理 (create, update, prime)
├── testing/      # 测试相关 (prime, run)
└── *.md          # 工具命令 (code-rabbit, prompt)
```

### 实践练习

#### 练习 1: 阅读命令文件
```bash
# 查看简单命令
cat ccpm/commands/pm/help.md
cat ccpm/commands/pm/prd-list.md

# 查看复杂命令
cat ccpm/commands/pm/epic-decompose.md
cat ccpm/commands/pm/issue-start.md

# 查看上下文命令
cat ccpm/commands/context/create.md
```

#### 练习 2: 分析命令结构
选择 3 个命令,分析:
1. **allowed-tools**: 使用了哪些工具?
2. **脚本调用**: 是否调用 shell 脚本?
3. **代理使用**: 是否启动子代理?
4. **输出格式**: 返回什么信息给用户?

### 关键文件清单

| 命令 | 文件路径 | 对应脚本 | 用途 |
|------|----------|----------|------|
| `/pm:init` | commands/pm/init.md | scripts/pm/init.sh | 初始化配置 |
| `/pm:prd-new` | commands/pm/prd-new.md | - | 创建 PRD |
| `/pm:epic-decompose` | commands/pm/epic-decompose.md | - | 分解任务 |
| `/pm:epic-sync` | commands/pm/epic-sync.md | scripts/pm/epic-sync.sh | 同步 GitHub |
| `/pm:next` | commands/pm/next.md | scripts/pm/next.sh | 获取下一任务 |
| `/context:create` | commands/context/create.md | - | 创建上下文 |

### 学习要点

1. **命令 ≠ 脚本**: 命令是给 Claude 的指令,脚本是实际执行
2. **allowed-tools 限制**: 确保命令只使用必要的工具
3. **代理隔离**: 复杂命令通过代理保持主上下文清洁
4. **错误处理**: 命令包含前置检查和错误提示

### 完成标准
✅ 理解 Markdown 命令如何被 Claude Code 执行
✅ 能区分哪些命令调用脚本,哪些由 Claude 直接处理
✅ 理解 allowed-tools 的作用

---

## 🤖 阶段 3: 学习代理系统(Agents)的设计和使用

### 学习目标
理解代理如何隔离上下文,避免信息过载

### 核心哲学

> "不要拟人化子代理。使用它们来组织提示并省略上下文。当子代理可以做大量工作,但只向主对话线程提供少量信息时,它们效果最好。"
>
> – Adam Wolff, Anthropic

### 代理 vs 直接操作

| 场景 | ❌ 直接操作 | ✅ 使用代理 |
|------|-------------|-------------|
| 运行测试 | 输出污染主对话 | test-runner 返回摘要 |
| 分析 10 个文件 | 上下文爆炸 | code-analyzer 返回关键发现 |
| 读取日志文件 | 数千行输出 | file-analyzer 提取洞察 |
| 并行实现 | 单线程串行 | parallel-worker 协调多代理 |

### 四个核心代理

#### 1. code-analyzer (代码分析器)
```markdown
**用途**: 跨多文件追踪逻辑流,查找 bug
**模式**: 搜索 → 分析 → 返回 bug 报告
**返回**: 精简的 bug 列表和修复建议
```

**使用场景**:
- 追踪函数调用链
- 查找内存泄漏
- 验证重构是否正确

#### 2. test-runner (测试执行器)
```markdown
**用途**: 执行测试而不污染主线程
**模式**: 运行测试 → 记录到日志 → 分析结果 → 返回摘要
**返回**: 测试通过/失败统计 + 失败分析
```

**为什么需要**:
- 测试输出通常很冗长(数百行)
- 主对话只需要知道是否通过和失败原因
- 日志保存在 `.claude/logs/` 供后续查看

#### 3. parallel-worker (并行协调器)
```markdown
**用途**: 协调一个 Issue 的多个并行工作流
**模式**: 读取分析 → 派生子代理 → 合并结果 → 返回摘要
**返回**: 所有并行工作的整合状态
```

**并行场景**:
```
Issue #1234: 用户认证
├── Agent A: 数据库迁移
├── Agent B: API 端点实现
├── Agent C: UI 组件开发
└── Agent D: 测试套件编写
```

#### 4. file-analyzer (文件分析器)
```markdown
**用途**: 读取和总结冗长文件
**模式**: 读取 → 提取洞察 → 返回摘要
**返回**: 关键发现(80-90% 压缩)
```

**适用文件**:
- 日志文件
- API 响应
- 配置文件
- 错误报告

### 实践练习

#### 练习 1: 阅读代理定义
```bash
cat ccpm/agents/code-analyzer.md
cat ccpm/agents/test-runner.md
cat ccpm/agents/parallel-worker.md
cat ccpm/agents/file-analyzer.md
```

分析每个代理的:
- 任务边界(做什么/不做什么)
- 输入期望
- 输出格式
- 何时使用

#### 练习 2: 理解代理层级
```
主对话 (战略层)
  ├── /pm:issue-start
  └── parallel-worker (协调层)
      ├── Agent 1: 数据库
      ├── Agent 2: API
      ├── Agent 3: UI
      └── Agent 4: 测试
```

### 反模式警告

❌ **错误用法**:
- 创建"数据库专家代理"(代理不是专家,它们是同一个模型)
- 代理返回冗长输出(违背了上下文隔离的目的)
- 代理之间相互通信(应该由协调器代理管理)
- 简单任务使用代理(增加不必要的复杂性)

✅ **正确用法**:
- 处理大量信息时使用代理
- 返回信息控制在 10-20% 的原始量
- 单一用途,清晰的输入/输出契约

### 完成标准
✅ 理解代理是"上下文防火墙"而非"专家"
✅ 能判断何时使用代理 vs 直接操作
✅ 理解代理如何协调多个并行工作流

---

## 🚀 阶段 4: 实践 - 运行初始化流程,创建第一个 PRD

### 学习目标
通过实践掌握完整工作流程

### 前置准备

#### 检查环境
```bash
# 检查 git 仓库
git status

# 检查 gh CLI (可选,用于 GitHub 集成)
gh --version

# 检查目录结构
ls ccpm/
```

### 实践步骤

#### 步骤 1: 初始化项目
```bash
/pm:init
```

**期望结果**:
- 安装 gh CLI (如果未安装)
- 认证 GitHub
- 安装 gh-sub-issue 扩展
- 创建必要目录
- 更新 .gitignore

**检查点**:
```bash
# 验证目录已创建
ls -la ccpm/prds/
ls -la ccpm/epics/
ls -la ccpm/context/

# 验证 .gitignore 已更新
cat .gitignore | grep "ccpm/epics"
```

#### 步骤 2: 创建项目上下文
```bash
/context:create
```

**这个命令会做什么**:
- 分析项目结构
- 检测技术栈
- 识别架构模式
- 生成上下文文档

**生成的文件**:
```bash
ls ccpm/context/
# 可能包含:
# - architecture.md
# - dependencies.md
# - patterns.md
# - overview.md
```

#### 步骤 3: 创建第一个 PRD

**选择简单功能**: 用户个人资料页面

```bash
/pm:prd-new user-profile
```

**互动过程**:
Claude 会问你一系列问题:
1. 功能的核心目的是什么?
2. 目标用户是谁?
3. 成功标准是什么?
4. 有哪些约束?
5. 技术要求?

**回答示例**:
```
目的: 允许用户查看和编辑个人资料
用户: 已登录的应用用户
成功标准:
  - 能查看当前资料
  - 能更新姓名、邮箱、头像
  - 更改即时保存
约束: 必须验证邮箱格式,头像限制 2MB
```

**检查生成的 PRD**:
```bash
cat ccpm/prds/user-profile.md
```

**PRD 结构示例**:
```markdown
---
name: user-profile
created: 2025-10-17T10:00:00Z
status: draft
---

# PRD: User Profile

## Vision
[愿景描述]

## User Stories
- As a user, I want to...

## Success Criteria
- [ ] 功能完整
- [ ] 测试覆盖率 > 80%

## Technical Requirements
[技术要求]

## Constraints
[约束条件]
```

#### 步骤 4: 转换为 Epic

```bash
/pm:prd-parse user-profile
```

**这个命令会做什么**:
- 读取 PRD
- 进行技术分析
- 做出架构决策
- 生成 Epic 文件

**检查 Epic**:
```bash
cat ccpm/epics/user-profile/epic.md
```

**Epic 结构示例**:
```markdown
---
name: user-profile
prd: user-profile
created: 2025-10-17T10:30:00Z
status: planning
---

# Epic: User Profile Implementation

## Technical Approach
- 前端: React + React Hook Form
- 后端: REST API
- 存储: PostgreSQL user_profiles 表
- 文件上传: AWS S3 / Cloudflare R2

## Architecture Decisions
1. 使用表单验证库避免手写验证
2. 头像上传使用预签名 URL
3. 乐观更新提升 UX

## Dependencies
- 需要现有的认证系统
- 需要文件上传服务

## Risks
- 头像上传可能需要 CORS 配置
```

#### 步骤 5: 分解为任务

```bash
/pm:epic-decompose user-profile
```

**生成任务文件**:
```bash
ls ccpm/epics/user-profile/
# 输出:
# epic.md
# 001.md  (数据库 schema)
# 002.md  (API 端点)
# 003.md  (前端组件)
# 004.md  (测试)
```

**检查任务文件**:
```bash
cat ccpm/epics/user-profile/001.md
```

**任务文件结构**:
```markdown
---
name: Database schema for user profiles
epic: user-profile
status: open
created: 2025-10-17T11:00:00Z
parallel: false
depends_on: []
effort: 2
---

# Task: Database Schema for User Profiles

## Description
创建 user_profiles 表存储用户资料信息

## Technical Details
- 表名: user_profiles
- 字段: id, user_id (FK), display_name, bio, avatar_url
- 索引: user_id (unique)

## Acceptance Criteria
- [ ] 迁移文件已创建
- [ ] 可以成功运行 up/down 迁移
- [ ] 添加了合适的约束和索引
- [ ] 文档更新

## Files to Create/Modify
- migrations/XXX_create_user_profiles.sql
- docs/database.md
```

#### 步骤 6: 查看项目状态

```bash
# 查看 Epic 和所有任务
/pm:epic-show user-profile

# 查看整体项目状态
/pm:status

# 列出所有 PRD
/pm:prd-list
```

### 观察重点

#### 1. PRD 质量
- [ ] 需求描述清晰吗?
- [ ] 用户故事完整吗?
- [ ] 成功标准可量化吗?
- [ ] 技术约束明确吗?

#### 2. Epic 技术决策
- [ ] 技术选型合理吗?
- [ ] 架构决策有充分理由吗?
- [ ] 依赖识别完整吗?
- [ ] 风险评估充分吗?

#### 3. 任务分解
- [ ] 任务粒度合适吗?(不太大也不太小)
- [ ] 验收标准明确吗?
- [ ] 任务依赖正确吗?
- [ ] 哪些任务可以并行?

### 可选: 同步到 GitHub

**如果配置了 GitHub**:
```bash
/pm:epic-sync user-profile
```

**这会做什么**:
1. 创建 Epic Issue (#1234)
2. 创建任务 Issues (#1235, #1236, ...)
3. 建立父子关系(使用 gh-sub-issue)
4. 重命名任务文件: `001.md` → `1235.md`

**验证**:
```bash
# 查看 GitHub Issues
gh issue list --label "epic:user-profile"

# 查看本地文件
ls ccpm/epics/user-profile/
# 现在看到: 1234.md, 1235.md, 1236.md...
```

### 完成标准
✅ 成功创建 PRD 并理解其结构
✅ 能将 PRD 转换为技术 Epic
✅ 理解任务分解的粒度和依赖关系
✅ 知道如何查看项目状态

---

## 🔧 阶段 5: 深入脚本实现,理解 GitHub 集成机制

### 学习目标
理解底层实现细节和 GitHub API 集成

### 核心配置文件

#### 1. ccpm.config - 仓库配置

```bash
cat ccpm/ccpm.config
```

**关键功能**:
```bash
# 从 git remote 检测仓库
get_github_repo() {
    local remote_url=$(git remote get-url origin 2>/dev/null)
    # 处理 HTTPS: https://github.com/user/repo.git
    # 处理 SSH: git@github.com:user/repo.git
    # 提取: user/repo
}

# 导出给 gh CLI 使用
export GH_REPO="$GITHUB_REPO"

# 包装函数,自动指定仓库
gh_issue_create() {
    gh issue create --repo "$GITHUB_REPO" "$@"
}
```

**学习要点**:
- 如何解析不同格式的 git remote URL
- 环境变量 `CCPM_GITHUB_REPO` 可以覆盖自动检测
- `GH_REPO` 环境变量告诉 gh CLI 使用哪个仓库

#### 2. settings.local.json - 权限配置

```bash
cat ccpm/settings.local.json
```

**权限列表**:
```json
{
  "permissions": {
    "allow": [
      "Bash(gh:*)",           // 允许所有 gh CLI 命令
      "Bash(git:*)",          // 允许所有 git 命令
      "Bash(npm:*)",          // 允许包管理器
      "List(**)",             // 允许列出所有文件
      "WebFetch(domain:github.com)"  // 允许访问 GitHub
    ]
  }
}
```

**理解权限系统**:
- Claude Code 使用白名单控制工具使用
- `*` 通配符匹配任意参数
- 限制访问可以防止意外操作

### 关键脚本分析

#### 1. init.sh - 初始化脚本

```bash
cat ccpm/scripts/pm/init.sh
```

**学习要点**:
```bash
# 检查 gh CLI 是否安装
if ! command -v gh &> /dev/null; then
    # 安装逻辑
fi

# 检查是否已认证
gh auth status || gh auth login

# 安装 gh-sub-issue 扩展
gh extension install yahsan2/gh-sub-issue

# 创建目录
mkdir -p ccpm/{prds,epics,context}

# 更新 .gitignore
echo "ccpm/epics/" >> .gitignore
```

**关键点**:
- 幂等性: 多次运行应该安全
- 错误处理: 检查命令是否存在再执行
- gh-sub-issue: 用于创建父子 Issue 关系

#### 2. epic-sync.sh - GitHub 同步脚本

**核心逻辑** (简化):
```bash
# 1. Source 配置获取仓库信息
source ccpm/ccpm.config

# 2. 读取 Epic 文件
epic_name="$1"
epic_file="ccpm/epics/$epic_name/epic.md"

# 3. 创建 Epic Issue
epic_body=$(cat "$epic_file")
epic_number=$(gh issue create \
    --repo "$GITHUB_REPO" \
    --title "[Epic] $epic_name" \
    --body "$epic_body" \
    --label "epic:$epic_name")

# 4. 遍历任务文件
for task_file in ccpm/epics/$epic_name/[0-9]*.md; do
    task_body=$(cat "$task_file")

    # 5. 创建子 Issue
    task_number=$(gh sub-issue create "$epic_number" \
        --title "Task: ..." \
        --body "$task_body" \
        --label "task:$epic_name")

    # 6. 重命名文件
    mv "$task_file" "ccpm/epics/$epic_name/$task_number.md"

    # 7. 更新 frontmatter
    # 添加 github_issue: $task_number
done
```

**学习要点**:
1. **配置加载**: `source ccpm.config` 获取 $GITHUB_REPO
2. **Issue 创建**: `gh issue create --repo` 确保操作正确仓库
3. **父子关系**: `gh sub-issue create` 建立层级关系
4. **文件重命名**: `001.md` → `1235.md` 匹配 Issue 编号
5. **Frontmatter 更新**: 记录 GitHub Issue ID

#### 3. next.sh - 智能任务推荐

```bash
cat ccpm/scripts/pm/next.sh
```

**推荐算法**:
```bash
# 1. 扫描所有 Epic
for epic_dir in ccpm/epics/*/; do
    # 2. 读取任务文件
    for task_file in "$epic_dir"/*.md; do
        # 3. 解析 frontmatter
        status=$(yq e '.status' "$task_file")
        parallel=$(yq e '.parallel' "$task_file")
        depends_on=$(yq e '.depends_on[]' "$task_file")

        # 4. 检查是否可执行
        if [ "$status" = "open" ] && dependencies_met; then
            # 5. 计算优先级
            priority=$(calculate_priority "$task_file")
            tasks+=("$priority|$task_file")
        fi
    done
done

# 6. 排序并推荐
sort -rn | head -1
```

**优先级因素**:
- Epic 状态(正在进行 > 计划中)
- 任务依赖(无依赖 > 有依赖)
- 任务effort(低effort优先,快速完成)
- 并行标记(parallel: true 优先)

### GitHub 集成深度理解

#### gh-sub-issue 扩展

**为什么需要**:
- GitHub API 原生不支持 Issue 父子关系
- Projects API 太复杂,不适合简单场景

**工作原理**:
```bash
# 创建子 Issue
gh sub-issue create 1234 \
    --title "Task 1" \
    --body "Description"

# 结果:
# - 创建新 Issue #1235
# - 在 #1234 添加任务列表: "- [ ] #1235"
# - 建立关联关系
```

**回退方案**:
如果扩展未安装:
- 手动在 Epic Issue body 添加任务列表
- 使用标签关联: `epic:feature-name`

#### Issue 状态同步

**本地 → GitHub**:
```bash
# 更新任务文件
status: in-progress

# 同步到 GitHub
/pm:issue-sync 1235
# 结果: 添加评论 "Status updated: in-progress"
```

**GitHub → 本地**:
```bash
# 从 GitHub 拉取更新
/pm:sync

# 结果: 更新本地文件的 status
```

### 实践练习

#### 练习 1: 模拟同步流程

```bash
# 1. 创建测试 Epic (不同步)
/pm:prd-new test-feature
/pm:prd-parse test-feature
/pm:epic-decompose test-feature

# 2. 检查生成的文件
ls ccpm/epics/test-feature/
# 看到: 001.md, 002.md, 003.md

# 3. 手动同步(如果配置了 GitHub)
/pm:epic-sync test-feature

# 4. 验证文件重命名
ls ccpm/epics/test-feature/
# 现在看到: epic.md, 1240.md, 1241.md, 1242.md

# 5. 检查 GitHub
gh issue view 1240
gh issue view 1241
```

#### 练习 2: 理解错误处理

```bash
# 故意触发错误: 没有配置 GitHub
unset GH_REPO
/pm:epic-sync test-feature

# 观察错误消息:
# "Error: Repository not configured"
# "Please ensure git remote is set"
```

#### 练习 3: 分析脚本流程

选择一个脚本,绘制流程图:
```
init.sh 流程:
1. 检查 gh 命令
   ├─ 存在 → 继续
   └─ 不存在 → 提示安装
2. 检查认证状态
   ├─ 已认证 → 继续
   └─ 未认证 → gh auth login
3. 安装扩展
4. 创建目录
5. 更新 .gitignore
```

### 完成标准
✅ 理解 ccpm.config 如何检测和配置仓库
✅ 知道 gh-sub-issue 的作用和回退方案
✅ 理解文件重命名的时机和原因
✅ 能阅读和理解核心脚本的逻辑

---

## 📏 阶段 6: 学习规则系统和最佳实践

### 学习目标
掌握项目编码规范和约定

### 规则文件概览

```bash
ls ccpm/rules/
```

**规则分类**:
- 操作规范: path-standards, github-operations, worktree-operations
- 数据处理: frontmatter-operations, strip-frontmatter
- 协作规范: agent-coordination, test-execution
- 技术约定: datetime, standard-patterns

### 核心规则详解

#### 1. path-standards.md - 路径处理规范

```bash
cat ccpm/rules/path-standards.md
```

**关键原则**:

**✅ 正确用法**:
```bash
# 使用绝对路径
cat /full/path/to/file.md

# 或明确的相对路径
cat ./ccpm/epics/feature/task.md

# 处理空格: 使用双引号
cat "ccpm/epic name/001.md"

# 路径变量: 始终引用
file_path="ccpm/prds/feature.md"
cat "$file_path"
```

**❌ 避免的做法**:
```bash
# 不要使用 cd
cd ccpm/epics && cat feature/task.md  # ❌
cat ccpm/epics/feature/task.md        # ✅

# 不要不引用空格路径
cat ccpm/epic name/001.md             # ❌
cat "ccpm/epic name/001.md"           # ✅

# 不要不引用变量
cat $file_path                        # ❌
cat "$file_path"                      # ✅
```

**原因**:
- 避免 cd 可以保持工作目录一致性
- 引用路径防止空格解析错误
- 引用变量防止空值或特殊字符问题

#### 2. github-operations.md - GitHub 操作规范

```bash
cat ccpm/rules/github-operations.md
```

**关键规则**:

**必须使用 --repo 参数**:
```bash
# ❌ 错误: 可能操作错误仓库
gh issue create --title "Bug"

# ✅ 正确: 明确指定仓库
source ccpm/ccpm.config
gh issue create --repo "$GITHUB_REPO" --title "Bug"
```

**使用包装函数**:
```bash
# ccpm.config 提供的包装
gh_issue_create() {
    gh issue create --repo "$GITHUB_REPO" "$@"
}

# 使用
gh_issue_create --title "Bug" --body "Description"
```

**错误处理**:
```bash
# 检查 gh 命令可用
if ! command -v gh &> /dev/null; then
    echo "Error: gh CLI not installed"
    exit 1
fi

# 检查认证状态
if ! gh auth status &> /dev/null; then
    echo "Error: Not authenticated with GitHub"
    exit 1
fi

# 检查仓库访问
if ! gh repo view "$GITHUB_REPO" &> /dev/null; then
    echo "Error: Cannot access repository $GITHUB_REPO"
    exit 1
fi
```

#### 3. frontmatter-operations.md - Frontmatter 处理

```bash
cat ccpm/rules/frontmatter-operations.md
```

**标准 Frontmatter 结构**:

**PRD 文件**:
```yaml
---
name: feature-name
created: 2025-10-17T10:00:00Z
status: draft | in-progress | implemented
author: Claude
---
```

**Epic 文件**:
```yaml
---
name: feature-name
prd: feature-name
created: 2025-10-17T10:00:00Z
updated: 2025-10-17T11:00:00Z
status: planning | in-progress | completed
progress: 30
---
```

**Task 文件**:
```yaml
---
name: Task title
epic: feature-name
status: open | in-progress | completed | blocked
created: 2025-10-17T10:00:00Z
updated: 2025-10-17T11:00:00Z
github_issue: 1234
parallel: true | false
depends_on: [1233, 1235]
effort: 1-5
assignee: human | claude
---
```

**读取 Frontmatter**:
```bash
# 使用 yq (YAML 处理器)
status=$(yq e '.status' task.md)
depends_on=$(yq e '.depends_on[]' task.md)

# 检查字段存在
if yq e 'has("parallel")' task.md; then
    parallel=$(yq e '.parallel' task.md)
fi
```

**更新 Frontmatter**:
```bash
# 更新单个字段
yq e -i '.status = "in-progress"' task.md
yq e -i '.updated = "2025-10-17T12:00:00Z"' task.md

# 添加新字段
yq e -i '.github_issue = 1234' task.md

# 更新数组
yq e -i '.depends_on += [1235]' task.md
```

#### 4. agent-coordination.md - 代理协调规范

```bash
cat ccpm/rules/agent-coordination.md
```

**何时使用代理**:

| 场景 | 使用代理? | 原因 |
|------|-----------|------|
| 读取 1-2 个文件 | ❌ | 直接操作更快 |
| 读取 5+ 个文件 | ✅ | 避免上下文过载 |
| 运行测试 | ✅ | 输出冗长 |
| 简单编辑 | ❌ | 不需要隔离 |
| 并行实现多个文件 | ✅ | 需要协调 |
| 分析日志文件 | ✅ | 提取关键信息 |

**代理通信协议**:
```bash
# 主对话 → 代理
Task: "Analyze authentication flow for memory leaks"
Agent: code-analyzer
Inputs: {
    files_to_check: ["auth/", "session/"],
    focus: "memory management"
}

# 代理 → 主对话
Result: {
    leaks_found: 2,
    details: [
        "auth/session.js:45 - Event listener not removed",
        "auth/cache.js:89 - Cached tokens never cleared"
    ],
    recommendations: "Use WeakMap for cache"
}
```

**代理状态管理**:
```bash
# 代理工作目录
ccpm/epics/feature-name/.agents/
├── agent-1-db.log        # 数据库实现日志
├── agent-2-api.log       # API 实现日志
└── consolidated.md       # 合并结果
```

#### 5. test-execution.md - 测试执行规范

```bash
cat ccpm/rules/test-execution.md
```

**测试执行模式**:

**❌ 直接在主对话运行**:
```bash
# 会污染上下文
npm test
# 输出 500 行测试日志...
```

**✅ 通过代理运行**:
```bash
/testing:run

# 代理执行:
# 1. npm test > .claude/logs/test-run-123.log 2>&1
# 2. 分析日志
# 3. 返回摘要

# 主对话收到:
✅ 45 passed
❌ 2 failed:
  - auth.test.js:23 - Token validation failed
  - user.test.js:67 - Profile update timeout
```

**测试日志管理**:
```bash
# 日志保存
.claude/logs/
├── test-run-20251017-100000.log
├── test-run-20251017-110000.log
└── latest.log -> test-run-20251017-110000.log

# 查看详细日志
cat .claude/logs/latest.log
```

### 重要文档阅读

#### CONTEXT_ACCURACY.md - 上下文准确性

```bash
cat CONTEXT_ACCURACY.md
```

**关键要求**:

**1. 仅基于证据**:
```markdown
❌ "系统使用 Redux 进行状态管理"
   (没有实际检查文件)

✅ "基于 package.json 和 src/store/index.js,
    系统使用 Redux Toolkit 进行状态管理"
```

**2. 标记假设**:
```markdown
⚠️ Assumption - requires verification:
系统可能使用 JWT 认证,但未找到具体实现代码
```

**3. 使用谨慎措辞**:
```markdown
❌ "API 使用 RESTful 架构"
✅ "API appears to follow RESTful conventions"
✅ "基于路由结构,likely使用 REST 模式"
```

**4. 自我验证问题**:
- "我能指出证明这一点的具体文件吗?"
- "这是基于实际代码还是我的推断?"
- "我是否查看了足够多的示例来得出这个结论?"

#### COMMANDS.md - 完整命令参考

```bash
cat COMMANDS.md
```

**命令分类回顾**:
- Context: `/context:create`, `/context:update`, `/context:prime`
- Testing: `/testing:prime`, `/testing:run`
- Utility: `/prompt`, `/re-init`
- Review: `/code-rabbit`

### 实践练习

#### 练习 1: 路径标准审查

审查这些命令,找出问题:
```bash
# A
cd ccpm/epics && cat feature/001.md

# B
file=ccpm/prds/$name.md; cat $file

# C
cat ccpm/my epic/task.md

# D
cat ./ccpm/epics/feature/001.md
```

<details>
<summary>答案</summary>

- A: 使用了 cd,应该用完整路径
- B: $file 未引用,应该 "$file"
- C: 路径有空格未引用,应该 "ccpm/my epic/task.md"
- D: ✅ 正确
</details>

#### 练习 2: Frontmatter 操作

编写命令完成:
1. 将任务 001.md 状态改为 in-progress
2. 添加 github_issue: 1234
3. 更新 updated 时间戳
4. 添加依赖: depends_on: [1233]

<details>
<summary>答案</summary>

```bash
yq e -i '.status = "in-progress"' ccpm/epics/feature/001.md
yq e -i '.github_issue = 1234' ccpm/epics/feature/001.md
yq e -i '.updated = "2025-10-17T12:00:00Z"' ccpm/epics/feature/001.md
yq e -i '.depends_on = [1233]' ccpm/epics/feature/001.md
```
</details>

#### 练习 3: 代理决策

判断这些场景是否应该使用代理:

1. 读取单个配置文件
2. 运行集成测试套件
3. 修改一个函数的变量名
4. 分析 10 个组件的性能问题
5. 读取 500 行的错误日志
6. 创建新的 React 组件
7. 并行实现 API + UI + 测试

<details>
<summary>答案</summary>

1. ❌ 直接读取
2. ✅ test-runner 代理
3. ❌ 直接编辑
4. ✅ code-analyzer 代理
5. ✅ file-analyzer 代理
6. ❌ 直接创建
7. ✅ parallel-worker 代理
</details>

### 完成标准
✅ 理解并能应用路径处理规范
✅ 知道如何安全地操作 GitHub
✅ 能正确读写 Frontmatter
✅ 理解代理使用的时机和原因
✅ 掌握测试执行的最佳实践
✅ 知道如何确保上下文准确性

---

## 🎓 阶段 7: 实践 - 完成一个完整的功能开发周期

### 学习目标
端到端实践,整合所有知识

### 项目选择

建议为 CCPM 系统本身添加一个新功能,这样:
- 可以实际运行代码
- 理解项目内部机制
- 贡献真实价值

**推荐功能想法**:
1. **进度报告导出**: 导出 Epic 进度为 Markdown/JSON
2. **任务时间追踪**: 记录每个任务的实际耗时
3. **依赖可视化**: 生成任务依赖关系图
4. **自动标签管理**: 根据任务类型自动添加 GitHub 标签
5. **通知系统**: 任务完成时发送通知

### 完整实践流程

#### 第 1 步: 创建 PRD (15-30 分钟)

```bash
/pm:prd-new progress-export
```

**详细回答头脑风暴问题**:

**功能目的**:
```
允许用户导出 Epic 和任务的当前进度状态,
用于分享给团队、生成报告、或存档记录
```

**目标用户**:
```
- 项目经理: 需要向利益相关者报告进度
- 开发者: 想要快速分享当前状态
- 团队: 需要在站会上展示进度
```

**用户故事**:
```
- As a PM, I want to export Epic progress as Markdown
  so that I can share it in docs/Slack
- As a developer, I want to export as JSON
  so that I can integrate with other tools
- As a team lead, I want a summary view
  so that I can quickly see overall progress
```

**成功标准**:
```
- 支持导出为 Markdown 和 JSON 格式
- 包含 Epic 基本信息、任务列表、完成百分比
- 命令执行时间 < 2 秒
- 输出格式清晰,易于阅读
```

**技术要求**:
```
- 新命令: /pm:export <epic-name> [--format=md|json]
- 读取 Epic 和任务文件
- 计算进度统计
- 格式化输出
```

**约束**:
```
- 不依赖 GitHub API (纯本地实现)
- 输出应该可以直接复制粘贴
- 支持管道输出: /pm:export feature > report.md
```

**审查 PRD**:
```bash
cat ccpm/prds/progress-export.md
```

检查:
- [ ] 需求清晰明确
- [ ] 用户故事完整
- [ ] 成功标准可验证
- [ ] 技术要求具体

#### 第 2 步: 转换为 Epic (10-20 分钟)

```bash
/pm:prd-parse progress-export
```

**审查 Epic**:
```bash
cat ccpm/epics/progress-export/epic.md
```

**期望看到**:

**技术方案**:
- 命令文件: `ccpm/commands/pm/export.md`
- 脚本实现: `ccpm/scripts/pm/export.sh`
- 使用工具: bash, yq, jq

**架构决策**:
1. 纯 shell 脚本实现(无需额外依赖)
2. 支持模板系统(Markdown/JSON 模板)
3. 使用 yq 解析 Frontmatter
4. 使用 jq 生成 JSON 输出

**实现步骤**:
1. 读取 Epic 文件元数据
2. 扫描所有任务文件
3. 提取状态信息
4. 计算统计数据
5. 根据格式渲染输出

**依赖**:
- yq (YAML 处理器)
- jq (JSON 处理器)
- 现有的 frontmatter-operations 规则

**风险**:
- 不同操作系统的 shell 兼容性
- 大型 Epic 的性能问题
- Frontmatter 格式不一致

**手动完善** (如果需要):
```bash
# 编辑 Epic 添加更多细节
Edit ccpm/epics/progress-export/epic.md
```

#### 第 3 步: 分解任务 (10-15 分钟)

```bash
/pm:epic-decompose progress-export
```

**期望任务**:
```bash
ls ccpm/epics/progress-export/
# 应该看到:
# epic.md
# 001.md - 创建命令定义文件
# 002.md - 实现核心导出脚本
# 003.md - 添加 Markdown 格式支持
# 004.md - 添加 JSON 格式支持
# 005.md - 编写测试
# 006.md - 更新文档
```

**审查任务分解**:
```bash
cat ccpm/epics/progress-export/001.md
```

**检查每个任务**:
- [ ] 名称清晰
- [ ] 描述完整
- [ ] 验收标准明确
- [ ] effort 估算合理
- [ ] parallel 标记正确
- [ ] depends_on 依赖准确

**调整并行性** (如果需要):
```bash
# 任务 003 和 004 可以并行(不同格式)
yq e -i '.parallel = true' ccpm/epics/progress-export/003.md
yq e -i '.parallel = true' ccpm/epics/progress-export/004.md

# 任务 005 依赖 002, 003, 004
yq e -i '.depends_on = [2, 3, 4]' ccpm/epics/progress-export/005.md
```

#### 第 4 步: 同步到 GitHub (可选,5 分钟)

**如果配置了 GitHub**:
```bash
/pm:epic-sync progress-export
```

**验证**:
```bash
# 查看创建的 Issues
gh issue list --label "epic:progress-export"

# 查看 Epic Issue
gh issue view <epic-number>

# 查看文件重命名
ls ccpm/epics/progress-export/
```

**如果使用本地模式**: 跳过此步骤

#### 第 5 步: 开始实现 (主要时间)

**获取第一个任务**:
```bash
/pm:next
```

**应该返回**: 任务 001 (创建命令定义文件)

**实现任务 001**:
```bash
# 创建命令文件
cat > ccpm/commands/pm/export.md << 'EOF'
---
allowed-tools: Bash(bash ccpm/scripts/pm/export.sh)
---

# Export Epic Progress

Export Epic and task progress to various formats.

## Usage

```bash
/pm:export <epic-name> [--format=md|json]
```

## Examples

```bash
# Export as Markdown (default)
/pm:export user-profile

# Export as JSON
/pm:export user-profile --format=json

# Save to file
/pm:export user-profile > report.md
```

## Implementation

!bash ccpm/scripts/pm/export.sh "$@"
EOF
```

**更新任务状态**:
```bash
yq e -i '.status = "completed"' ccpm/epics/progress-export/001.md
yq e -i '.updated = "2025-10-17T14:00:00Z"' ccpm/epics/progress-export/001.md
```

**如果同步了 GitHub**:
```bash
/pm:issue-sync <issue-number>
```

**实现任务 002** (核心脚本):
```bash
# 创建脚本文件
cat > ccpm/scripts/pm/export.sh << 'EOF'
#!/bin/bash
set -euo pipefail

# 解析参数
epic_name="$1"
format="${2:-md}"  # 默认 markdown

# 检查 Epic 存在
epic_dir="ccpm/epics/$epic_name"
if [ ! -d "$epic_dir" ]; then
    echo "Error: Epic '$epic_name' not found" >&2
    exit 1
fi

# 读取 Epic 元数据
epic_file="$epic_dir/epic.md"
epic_title=$(yq e '.name' "$epic_file")
epic_status=$(yq e '.status' "$epic_file")

# 收集任务信息
total_tasks=0
completed_tasks=0
in_progress_tasks=0
open_tasks=0

tasks_info=()

for task_file in "$epic_dir"/[0-9]*.md; do
    [ -f "$task_file" ] || continue

    total_tasks=$((total_tasks + 1))

    name=$(yq e '.name' "$task_file")
    status=$(yq e '.status' "$task_file")

    case "$status" in
        completed) completed_tasks=$((completed_tasks + 1)) ;;
        in-progress) in_progress_tasks=$((in_progress_tasks + 1)) ;;
        open) open_tasks=$((open_tasks + 1)) ;;
    esac

    tasks_info+=("$status|$name")
done

# 计算百分比
if [ "$total_tasks" -gt 0 ]; then
    progress=$((completed_tasks * 100 / total_tasks))
else
    progress=0
fi

# 根据格式输出
case "$format" in
    md)
        echo "# Epic: $epic_title"
        echo ""
        echo "**Status**: $epic_status"
        echo "**Progress**: $progress% ($completed_tasks/$total_tasks)"
        echo ""
        echo "## Task Summary"
        echo "- ✅ Completed: $completed_tasks"
        echo "- 🔄 In Progress: $in_progress_tasks"
        echo "- 📝 Open: $open_tasks"
        echo ""
        echo "## Tasks"
        for task_info in "${tasks_info[@]}"; do
            status="${task_info%%|*}"
            name="${task_info#*|}"
            case "$status" in
                completed) icon="✅" ;;
                in-progress) icon="🔄" ;;
                open) icon="📝" ;;
                *) icon="❓" ;;
            esac
            echo "- $icon $name"
        done
        ;;

    json)
        echo "{"
        echo "  \"epic\": \"$epic_title\","
        echo "  \"status\": \"$epic_status\","
        echo "  \"progress\": $progress,"
        echo "  \"summary\": {"
        echo "    \"total\": $total_tasks,"
        echo "    \"completed\": $completed_tasks,"
        echo "    \"in_progress\": $in_progress_tasks,"
        echo "    \"open\": $open_tasks"
        echo "  },"
        echo "  \"tasks\": ["
        first=true
        for task_info in "${tasks_info[@]}"; do
            status="${task_info%%|*}"
            name="${task_info#*|}"
            [ "$first" = false ] && echo ","
            echo -n "    {\"name\": \"$name\", \"status\": \"$status\"}"
            first=false
        done
        echo ""
        echo "  ]"
        echo "}"
        ;;

    *)
        echo "Error: Unsupported format '$format'" >&2
        exit 1
        ;;
esac
EOF

chmod +x ccpm/scripts/pm/export.sh
```

**测试脚本**:
```bash
# 使用之前创建的 Epic 测试
bash ccpm/scripts/pm/export.sh user-profile

# 测试 JSON 格式
bash ccpm/scripts/pm/export.sh user-profile json
```

**更新任务状态**:
```bash
yq e -i '.status = "completed"' ccpm/epics/progress-export/002.md
```

**实现任务 003 和 004**:
(实际上在任务 002 中已经实现了两种格式,这里可以标记为完成或添加增强功能)

**实现任务 005** (测试):
```bash
# 创建测试脚本
cat > ccpm/scripts/pm/test-export.sh << 'EOF'
#!/bin/bash

echo "Testing /pm:export command..."

# Test 1: Export existing epic
echo "Test 1: Export as Markdown"
if bash ccpm/scripts/pm/export.sh user-profile > /dev/null; then
    echo "✅ Markdown export successful"
else
    echo "❌ Markdown export failed"
    exit 1
fi

# Test 2: Export as JSON
echo "Test 2: Export as JSON"
if bash ccpm/scripts/pm/export.sh user-profile json | jq . > /dev/null; then
    echo "✅ JSON export successful and valid"
else
    echo "❌ JSON export failed or invalid"
    exit 1
fi

# Test 3: Non-existent epic
echo "Test 3: Non-existent epic"
if bash ccpm/scripts/pm/export.sh non-existent 2>/dev/null; then
    echo "❌ Should have failed for non-existent epic"
    exit 1
else
    echo "✅ Correctly handled non-existent epic"
fi

echo "All tests passed!"
EOF

chmod +x ccpm/scripts/pm/test-export.sh

# 运行测试
bash ccpm/scripts/pm/test-export.sh
```

**实现任务 006** (文档):
```bash
# 更新 COMMANDS.md
cat >> COMMANDS.md << 'EOF'

### `/pm:export`
- **Purpose**: Export Epic progress to various formats
- **Usage**: `/pm:export <epic-name> [--format=md|json]`
- **Description**: Exports Epic and task progress for sharing or reporting.
- **Output Formats**:
  - `md` (default): Human-readable Markdown
  - `json`: Machine-readable JSON for integration
- **When to use**: When you need to share progress or integrate with other tools
- **Output**: Formatted progress report to stdout

#### Examples

```bash
# Export as Markdown
/pm:export user-profile

# Export as JSON
/pm:export user-profile --format=json

# Save to file
/pm:export user-profile > weekly-report.md
```
EOF
```

#### 第 6 步: 测试和验证 (15-30 分钟)

**功能测试**:
```bash
# 1. 测试基本功能
/pm:export progress-export

# 2. 测试 JSON 格式
/pm:export progress-export --format=json

# 3. 测试导出到文件
/pm:export progress-export > test-report.md
cat test-report.md

# 4. 测试错误处理
/pm:export non-existent-epic  # 应该显示错误

# 5. 测试不同状态的 Epic
/pm:export user-profile  # 如果存在
```

**集成测试**:
```bash
# 创建测试 Epic
/pm:prd-new test-feature
/pm:prd-parse test-feature
/pm:epic-decompose test-feature

# 修改任务状态
yq e -i '.status = "completed"' ccpm/epics/test-feature/001.md
yq e -i '.status = "in-progress"' ccpm/epics/test-feature/002.md

# 导出测试
/pm:export test-feature
```

**预期输出**:
```markdown
# Epic: test-feature

**Status**: planning
**Progress**: 33% (1/3)

## Task Summary
- ✅ Completed: 1
- 🔄 In Progress: 1
- 📝 Open: 1

## Tasks
- ✅ Task 1 name
- 🔄 Task 2 name
- 📝 Task 3 name
```

#### 第 7 步: 完成和关闭 (5-10 分钟)

**标记所有任务完成**:
```bash
for task in ccpm/epics/progress-export/*.md; do
    [ "$task" = "ccpm/epics/progress-export/epic.md" ] && continue
    yq e -i '.status = "completed"' "$task"
done
```

**更新 Epic 进度**:
```bash
/pm:epic-refresh progress-export
```

**关闭 Epic**:
```bash
/pm:epic-close progress-export
```

**如果同步了 GitHub**:
```bash
# 同步所有任务状态
for issue_id in <list-of-issue-ids>; do
    /pm:issue-sync $issue_id
done

# 关闭 Epic Issue
/pm:issue-close <epic-issue-id>
```

**创建 Git 提交**:
```bash
git add ccpm/commands/pm/export.md
git add ccpm/scripts/pm/export.sh
git add ccpm/scripts/pm/test-export.sh
git add COMMANDS.md

git commit -m "feat: Add progress export command

Implements /pm:export command to export Epic progress in MD/JSON formats.

Features:
- Markdown format for human reading
- JSON format for tool integration
- Progress calculation
- Task status summary

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-Authored-By: Claude <noreply@anthropic.com>"
```

**可选: 创建 PR**:
```bash
git checkout -b feature/progress-export
git push -u origin feature/progress-export

gh pr create \
    --title "feat: Add progress export command" \
    --body "$(cat <<'EOF'
## Summary
- 新增 /pm:export 命令
- 支持 Markdown 和 JSON 格式导出
- 完整测试覆盖

## Test Plan
- [x] Markdown 格式导出正常
- [x] JSON 格式导出正常且有效
- [x] 错误处理正确
- [x] 文档已更新

🤖 Generated with [Claude Code](https://claude.com/claude-code)
EOF
)"
```

#### 第 8 步: 回顾和总结 (10-15 分钟)

**自我评估**:

**流程方面**:
- [ ] PRD 是否充分捕获了需求?
- [ ] Epic 的技术决策合理吗?
- [ ] 任务分解粒度合适吗?
- [ ] 并行标记准确吗?
- [ ] 依赖关系正确吗?

**实现方面**:
- [ ] 代码遵循了路径标准吗?
- [ ] 错误处理充分吗?
- [ ] 测试覆盖完整吗?
- [ ] 文档更新了吗?

**工具使用**:
- [ ] 何时使用了代理?为什么?
- [ ] 命令系统使用正确吗?
- [ ] Frontmatter 操作正确吗?

**学到的经验**:
```markdown
## 经验总结

### 做得好的地方
1. ...
2. ...

### 需要改进的地方
1. ...
2. ...

### 未来优化点
1. ...
2. ...
```

### 挑战任务

完成基础实践后,尝试这些进阶挑战:

#### 挑战 1: 并行实现
```bash
# 创建需要并行工作的 Epic
/pm:prd-new multi-component-feature

# 分解时标记并行任务
# 使用 parallel-worker 代理协调实现
```

#### 挑战 2: 自定义代理
```bash
# 创建新代理定义
cat > ccpm/agents/dependency-analyzer.md << 'EOF'
# Dependency Analyzer Agent

## Purpose
分析项目依赖关系并检测冲突或过时依赖

## Pattern
读取 package.json → 检查版本 → 返回建议

## Usage
当需要审计依赖或升级库时使用

## Returns
依赖问题列表和升级建议
EOF
```

#### 挑战 3: 自定义命令
```bash
# 创建工作流命令
cat > ccpm/commands/pm/weekly-report.md << 'EOF'
---
allowed-tools: Bash(bash ccpm/scripts/pm/*.sh)
---

# Generate Weekly Report

生成本周所有 Epic 的进度汇总报告
EOF
```

#### 挑战 4: GitHub Actions 集成
```yaml
# .github/workflows/sync-issues.yml
name: Sync CCPM Issues
on:
  push:
    paths:
      - 'ccpm/epics/**'
jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Sync to GitHub Issues
        run: |
          # 实现自动同步逻辑
```

### 完成标准
✅ 成功从 PRD 到完成交付整个功能
✅ 理解每个阶段的目的和输出
✅ 能独立判断何时使用代理
✅ 掌握任务状态管理和同步
✅ 能创建可维护的实现
✅ 理解整个系统如何协同工作

---

## 📊 学习成果检验

完成所有阶段后,你应该能够:

### 理论知识
- [ ] 解释 "No Vibe Coding" 原则
- [ ] 描述 5 阶段工作流
- [ ] 说明 PRD → Epic → Task → Issue 的追溯链
- [ ] 理解代理隔离的价值
- [ ] 掌握命令系统的架构

### 实践能力
- [ ] 独立创建 PRD
- [ ] 将 PRD 转换为技术 Epic
- [ ] 合理分解任务
- [ ] 标记并行任务和依赖
- [ ] 同步到 GitHub(如果适用)
- [ ] 使用代理处理复杂操作
- [ ] 更新任务状态和进度
- [ ] 完成功能开发

### 工具熟练度
- [ ] 使用所有核心 PM 命令
- [ ] 阅读和编辑 Frontmatter
- [ ] 编写 shell 脚本
- [ ] 使用 gh CLI
- [ ] 操作 Git worktrees(可选)

### 深度理解
- [ ] 理解系统设计权衡
- [ ] 知道何时使用本地模式 vs GitHub 模式
- [ ] 能解释每个设计决策的原因
- [ ] 可以提出改进建议

---

## 🎁 进阶学习资源

### 深入阅读

**1. Git Worktrees**
```bash
# 为什么 CCPM 使用 worktrees?
# - 隔离并行工作
# - 避免分支切换
# - 保持主工作区清洁

# 学习资源
git help worktree
# https://git-scm.com/docs/git-worktree
```

**2. gh CLI 高级用法**
```bash
# GitHub CLI 技巧
gh issue list --json number,title --jq '.[] | "\(.number): \(.title)"'
gh pr view --web
gh issue develop 1234  # 自动创建分支
```

**3. YAML/JSON 处理**
```bash
# yq 高级用法
yq e '.tasks[] | select(.status == "completed")' epic.md
yq e '.depends_on += [1234]' -i task.md

# jq 技巧
jq -r '.tasks[] | select(.status == "completed") | .name' export.json
```

### 社区资源

**1. Awesome Claude Code**
- https://github.com/hesreallyhim/awesome-claude-code
- 其他 Claude Code 项目和模式

**2. 项目仓库**
- https://github.com/automazeio/ccpm
- 查看 Issues 了解常见问题
- 查看 PRs 学习贡献方式

**3. 中文文档**
- zh-docs/README_ZH.md
- doc/COMMANDS_ZH.md
- doc/AGENTS_ZH.md

### 实验项目

**1. 为自己的项目定制 CCPM**
```bash
# Fork CCPM
# 修改命令模板
# 添加项目特定规则
# 创建自定义代理
```

**2. 集成其他工具**
```bash
# 集成 Jira
# 集成 Linear
# 集成 Notion
# 集成 Slack 通知
```

**3. 开发插件系统**
```bash
# 设计插件 API
# 创建插件管理命令
# 实现热加载
```

---

## 💡 学习技巧

### 1. 主动实践
- 不要只是阅读,要实际运行命令
- 尝试修改脚本,观察结果
- 创建测试 Epic 练习流程

### 2. 记录笔记
- 每个阶段记录关键发现
- 记录遇到的问题和解决方案
- 建立自己的知识库

### 3. 提出问题
- 遇到不理解的设计,问"为什么?"
- 思考"如果改成...会怎样?"
- 在 GitHub Issues 提问

### 4. 贡献代码
- 修复发现的 bug
- 添加新功能
- 改进文档
- 分享使用经验

### 5. 教别人
- 向同事介绍 CCPM
- 写使用教程
- 分享最佳实践
- 解答其他人的问题

---

## 🚀 下一步行动

现在就开始你的学习之旅:

### 立即开始
```bash
# 1. 阅读 README.md
cat README.md

# 2. 运行初始化
/pm:init

# 3. 创建第一个 PRD
/pm:prd-new my-first-feature

# 4. 探索生成的文件
cat ccpm/prds/my-first-feature.md
```

### 本周目标
- [ ] 完成阶段 1-3
- [ ] 创建至少一个完整的 PRD → Epic
- [ ] 理解代理系统

### 本月目标
- [ ] 完成所有 7 个阶段
- [ ] 为真实项目添加一个功能
- [ ] 能够教别人使用 CCPM

---

## 📞 获取帮助

遇到问题时:

1. **查看文档**: README.md, COMMANDS.md, AGENTS.md
2. **搜索 Issues**: 可能别人也遇到过
3. **提问**: 在 GitHub Issues 详细描述问题
4. **分享**: 说明你尝试了什么,结果如何

---

## 🎯 学习路径检查清单

打印或保存这个清单,跟踪你的进度:

```markdown
## CCPM 学习进度

### 阶段 1: 核心文档 □
- [ ] 阅读 README.md
- [ ] 阅读 LOCAL_MODE.md
- [ ] 阅读 CLAUDE.md
- [ ] 理解 "No Vibe Coding"
- [ ] 理解 5 阶段工作流

### 阶段 2: 命令系统 □
- [ ] 理解命令文件格式
- [ ] 查看 3+ 个命令实现
- [ ] 理解 allowed-tools
- [ ] 知道命令如何调用脚本

### 阶段 3: 代理系统 □
- [ ] 阅读 AGENTS.md
- [ ] 查看 4 个核心代理
- [ ] 理解代理 vs 直接操作
- [ ] 理解代理协调

### 阶段 4: 实践 PRD □
- [ ] 运行 /pm:init
- [ ] 创建第一个 PRD
- [ ] 转换为 Epic
- [ ] 分解为任务
- [ ] 理解文件结构

### 阶段 5: GitHub 集成 □
- [ ] 理解 ccpm.config
- [ ] 理解 gh-sub-issue
- [ ] 理解文件重命名
- [ ] 阅读核心脚本

### 阶段 6: 规则系统 □
- [ ] 学习路径标准
- [ ] 学习 GitHub 操作规范
- [ ] 学习 Frontmatter 操作
- [ ] 学习代理协调规范
- [ ] 理解准确性要求

### 阶段 7: 完整周期 □
- [ ] 选择功能
- [ ] 创建 PRD
- [ ] 生成 Epic
- [ ] 分解任务
- [ ] 实现功能
- [ ] 测试验证
- [ ] 完成交付
- [ ] 回顾总结

### 进阶挑战 □
- [ ] 并行实现功能
- [ ] 创建自定义代理
- [ ] 创建自定义命令
- [ ] 贡献到项目

## 完成日期: ___________
```

---

**祝你学习顺利!🎉**

记住: CCPM 不仅是一个工具,更是一种思维方式 — 规范驱动、上下文隔离、并行执行。掌握它将改变你的开发方式。
