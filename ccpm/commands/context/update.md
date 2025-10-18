---
allowed-tools: Bash, Read, Write, LS
---

# 更新上下文

此命令更新 `.claude/context/` 中的项目上下文文档以反映项目的当前状态。在每个开发会话结束时运行此命令以保持上下文准确。

## 必需规则

**重要提示：** 执行此命令之前，请阅读并遵循：
- `.claude/rules/datetime.md` - 获取真实的当前日期/时间

## 预检清单

在继续之前，完成这些验证步骤。
不要用预检进度打扰用户（"我不打算..."）。只需执行它们并继续。

### 1. 上下文验证
- 运行：`ls -la .claude/context/ 2>/dev/null`
- 如果目录不存在或为空：
  - 告知用户："❌ 没有要更新的上下文。请先运行 /context:create。"
  - 优雅退出
- 计数现有文件：`ls -1 .claude/context/*.md 2>/dev/null | wc -l`
- 报告："📁 发现 {count} 个上下文文件待检查更新"

### 2. 变更检测

收集有关已更改内容的信息：

**Git 变更：**
- 运行：`git status --short` 查看未提交的更改
- 运行：`git log --oneline -10` 查看最近的提交
- 运行：`git diff --stat HEAD~5..HEAD 2>/dev/null` 查看最近更改的文件

**文件修改：**
- 检查上下文文件年龄：`find .claude/context -name "*.md" -type f -exec ls -lt {} + | head -5`
- 注意哪些上下文文件最旧，可能需要更新

**依赖项变更：**
- Node.js: `git diff HEAD~5..HEAD package.json 2>/dev/null`
- Python: `git diff HEAD~5..HEAD requirements.txt pyproject.toml 2>/dev/null`
- Java: `git diff HEAD~5..HEAD pom.xml build.gradle build.gradle.kts 2>/dev/null`
- C#/.NET: `git diff HEAD~5..HEAD *.sln *.csproj 2>/dev/null`
- Ruby: `git diff HEAD~5..HEAD Gemfile Gemfile.lock 2>/dev/null`
- Rust: `git diff HEAD~5..HEAD Cargo.toml Cargo.lock 2>/dev/null`
- Go: `git diff HEAD~5..HEAD go.mod go.sum 2>/dev/null`
- PHP: `git diff HEAD~5..HEAD composer.json composer.lock 2>/dev/null`
- Dart/Flutter: `git diff HEAD~5..HEAD pubspec.yaml pubspec.lock 2>/dev/null`
- Swift: `git diff HEAD~5..HEAD Package.swift Package.resolved 2>/dev/null`
- C/C++: `git diff HEAD~5..HEAD CMakeLists.txt 2>/dev/null`
- 检查任何构建系统中是否添加了新依赖项或版本更改

### 3. 获取当前日期时间
- 运行：`date -u +"%Y-%m-%dT%H:%M:%SZ"`
- 存储以更新修改文件中的 `last_updated` 字段

## 说明

### 1. 系统化变更分析

对于每个上下文文件，确定是否需要更新：

**系统化检查每个文件：**
#### `progress.md` - **始终更新**
  - 检查：最近提交、当前分支、未提交更改
  - 更新：最新完成的工作、当前阻塞因素、后续步骤
  - 运行：`git log --oneline -5` 获取最近的提交消息
  - 如适用，包含完成百分比

#### `project-structure.md` - **如有更改则更新**
  - 检查：`git diff --name-status HEAD~10..HEAD | grep -E '^A'` 查找新文件
  - 更新：新目录、移动的文件、结构重组
  - 只在发生重大结构变化时更新

#### `tech-context.md` - **如依赖项更改则更新**
  - 检查：包文件中的新依赖项或版本更改
  - 更新：新库、升级版本、新开发工具
  - 包含安全更新或破坏性更改

#### `system-patterns.md` - **如架构更改则更新**
  - 检查：新设计模式、架构决策
  - 更新：采用的新模式、完成的重构
  - 只对重大架构变化更新

#### `product-context.md` - **如需求更改则更新**
  - 检查：实现的新功能、纳入的用户反馈
  - 更新：新用户故事、更改的需求
  - 包含产品方向的任何转变

#### `project-brief.md` - **很少更新**
  - 检查：只在基本项目目标更改时
  - 更新：重大范围变化、新目标
  - 通常保持稳定

#### `project-overview.md` - **重大里程碑时更新**
  - 检查：完成的主要功能、重大进展
  - 更新：功能状态、能力变化
  - 达到项目里程碑时更新

#### `project-vision.md` - **很少更新**
  - 检查：战略方向变化
  - 更新：仅对重大愿景转变
  - 通常保持稳定

#### `project-style-guide.md` - **如约定更改则更新**
  - 检查：新的 linting 规则、样式决策
  - 更新：约定更改、采用的新模式
  - 包含新模式的示例

### 2. 智能更新策略

**对于每个需要更新的文件：**

1. **读取现有文件** 以了解当前内容
2. **识别特定部分** 需要更新
3. **保留 frontmatter** 但更新 `last_updated` 字段：
   ```yaml
   ---
   created: [保留原始]
   last_updated: [使用 date 命令的真实日期时间]
   version: [如重大更新则递增，如 1.0 → 1.1]
   author: Claude Code PM System
   ---
   ```
4. **进行有针对性的更新** - 不要重写整个文件
5. **如有重大变化，在底部添加更新说明**：
   ```markdown
   ## 更新历史
   - {date}：{更改摘要}
   ```

### 3. 更新验证

更新每个文件后：
- 验证文件仍有有效的 frontmatter
- 检查文件大小合理（未损坏）
- 确保 markdown 格式得以保留
- 确认更新准确反映变化

### 4. 跳过优化

**跳过不需要更新的文件：**
- 如果未检测到相关更改，跳过该文件
- 在摘要中报告跳过的文件
- 如果内容未更改，不要更新时间戳
- 这保留了准确的"最后修改"信息

### 5. 错误处理

**常见问题：**
- **文件锁定：** "❌ 无法更新 {file} - 可能在编辑器中打开"
- **权限被拒绝：** "❌ 无法写入 {file} - 检查权限"
- **文件损坏：** "⚠️ {file} 似乎已损坏 - 跳过更新"
- **磁盘空间：** "❌ 更新的磁盘空间不足"

如果更新失败：
- 报告哪些文件已成功更新
- 注意哪些文件失败及原因
- 保留原始文件（不留下损坏状态）

### 6. 更新摘要

提供详细的更新摘要：

```
🔄 上下文更新完成

📊 更新统计：
  - 已扫描文件：{total_count}
  - 已更新文件：{updated_count}
  - 已跳过文件：{skipped_count}（无需更改）
  - 错误：{error_count}

📝 已更新文件：
  ✅ progress.md - 更新了最近提交、当前状态
  ✅ tech-context.md - 添加了 3 个新依赖项
  ✅ project-structure.md - 注明了新的 /utils 目录

⏭️ 已跳过文件（无更改）：
  - project-brief.md（最后更新：5 天前）
  - project-vision.md（最后更新：2 周前）
  - system-patterns.md（最后更新：3 天前）

⚠️ 问题：
  {任何警告或错误}

⏰ 最后更新：{timestamp}
🔄 下一步：定期运行此命令以保持上下文最新
💡 提示：重大更改？考虑运行 /context:create 进行完全刷新
```

### 7. 增量更新跟踪

**跟踪更新内容：**
- 注意每个文件的哪些部分被修改
- 保持更改的专注和精准
- 不要重新生成未更改的内容
- 保留格式和结构

### 8. 性能优化

对于大型项目：
- 可能时并行处理文件
- 显示进度："正在更新上下文文件... {current}/{total}"
- 跳过非常大的文件并发出警告
- 使用 git diff 快速识别更改区域

## 上下文收集命令

使用这些命令检测更改：
- 上下文目录：`.claude/context/`
- 当前 git 状态：`git status --short`
- 最近提交：`git log --oneline -10`
- 更改的文件：`git diff --name-only HEAD~5..HEAD 2>/dev/null`
- 分支信息：`git branch --show-current`
- 未提交更改：`git diff --stat`
- 新的未跟踪文件：`git ls-files --others --exclude-standard | head -10`
- 依赖项更改：检查 package.json、requirements.txt、pyproject.toml、composer.json、Gemfile、Cargo.toml、go.mod、pom.xml、build.gradle、build.gradle.kts、*.sln、*.csproj、Package.swift、pubspec.yaml、CMakeLists.txt 等

## 重要说明

- **只更新有实际更改的文件** - 保留准确的时间戳
- **始终使用真实日期时间** - 从系统时钟获取 `last_updated`
- **进行精准更新** - 不要重新生成整个文件
- **验证每次更新** - 确保文件保持有效
- **提供详细摘要** - 显示更改和未更改的内容
- **优雅地处理错误** - 不要损坏现有上下文

$ARGUMENTS
