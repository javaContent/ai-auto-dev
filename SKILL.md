---
name: ai-auto-dev
description: |
  AI医疗事业部多Agent编排总调度中枢 - 多需求并行自动开发的完整解决方案。

  **触发此技能的场景**（包含以下任一即触发）：
  - 用户明确说 "auto-dev-pro" 或 "多需求并行开发" + 需求号列表
  - 用户要求批量自动处理多个需求的开发任务
  - 用户需要一个总调度来协调多个编码Agent并行工作
  - 用户提到 "多Agent编排"、"全链路自动开发"、"并行调度"

  **核心能力**：多任务并行调度、Git Worktree隔离、步骤监控、重试机制、过程追踪

  **智能调度**：自动识别可用技能，通过子Agent执行，无需硬编码配置

  **⚠️ 自动执行模式**：此技能采用顺序推进模式，从 Step 0 顺序执行到 Step 11。每完成一个步骤立即推进到下一个，不等待用户输入，直到所有步骤完成。

  **⚠️ 子Agent强制执行原则**：所有步骤必须通过子Agent调用对应技能，禁止触发兜底逻辑直接用大模型处理。

  **⚠️ 前置依赖**：此技能假设需求设计文档已就绪（DOCS/{需求号}/需求设计/、原型设计、任务拆分），不执行PRD解析和架构设计步骤。

tags: [自动开发, 多任务并行, Agent编排, 全链路, 总调度中枢, 智能调度]
keywords: [ai-auto-dev, 批量自动开发, 多需求并行, Agent编排, 总调度, worktree, 智能识别]
priority: 10
requires_tools: [Agent, Bash, Read, Edit, Write, Glob, Grep]
requires_bins: [git]
metadata:
  author: lzw3
  version: 6.0.0
---

# ai-auto-dev 多Agent编排总调度中枢

## 概述

ai-auto-dev 统一接管全事业部所有产品线的AI自动化研发全流程（编码→评审→测试→提交）。

**⚠️ 关键说明**：此技能专注于开发执行阶段，假设需求设计文档已就绪：
- 需求设计文档：`DOCS/{需求号}/需求设计/requirement.md`
- 原型设计：`DOCS/{需求号}/需求设计/prototype/`
- 任务拆分：`DOCS/{需求号}/任务拆分/`

**核心职责**：多任务并行调度、Git Worktree管理、步骤监控与重试、过程文档追踪

---

## ⚠️ 核心执行原则：子Agent强制调用机制

**必须遵守的原则**：

```
┌─────────────────────────────────────────────────────────────────┐
│  子Agent强制执行原则                                              │
├─────────────────────────────────────────────────────────────────┤
│  1. 每个步骤必须通过 Agent 工具调用子Agent                         │
│  2. 子Agent prompt 必须明确指定技能文件路径                        │
│  3. 子Agent 必须严格执行技能定义的流程（禁止自主判断）              │
│  4. 禁止触发兜底逻辑（禁止直接用大模型处理）                        │
│  5. 子技能执行完毕后静默返回，主调度继续下一步                      │
└─────────────────────────────────────────────────────────────────┘
```

**子Agent调用标准模板**：

```markdown
Agent({
    subagent_type: "general-purpose",
    description: "{步骤名称} - 需求号 {需求号}",
    prompt: `
## ⚠️ 强制执行指令

你正在作为 ai-auto-dev 的子 Agent 执行任务。

### 任务信息
- 需求号：{需求号}
- Worktree路径：worktree-{需求号}
- 任务类型：{步骤名称}

### ⚠️ 技能执行要求（强制遵守）

**你必须严格执行以下技能文件定义的流程：**

1. 首先使用 Read 工具读取技能文件：
   - 文件路径：{技能文件路径}
   
2. **严格按照技能文件中定义的步骤顺序执行**：
   - 技能文件中的每个 Step 必须执行
   - 技能文件中的准出标准必须满足
   - **禁止跳过任何步骤**
   - **禁止自主简化流程**
   - **禁止触发兜底逻辑**

3. 技能文件中引用的 references/ 文件必须按需读取

4. 技能文件中定义的模板必须严格遵循

### 文档路径约定
- 调度日志：worktree-{需求号}/DOCS/{需求号}/sched_log.md
- 执行进度：worktree-{需求号}/DOCS/{需求号}/{步骤目录}/exec_prog.md

### 完成后动作
1. 更新 worktree-{需求号}/DOCS/{需求号}/sched_log.md 对应步骤状态为 success
2. 静默返回，不输出任何状态报告或总结
3. **禁止输出**：
   - ❌ 工作总结框
   - ❌ "完成"提示
   - ❌ "后续建议"
   - ❌ 任何形式的报告
`,
    model: "sonnet"
})
```

---

## ⚠️ 步骤与子技能映射表（强制遵守）

| 步骤 | 步骤名称 | 子技能名称 | 技能文件路径 | 调用方式 |
|------|----------|------------|--------------|----------|
| Step 0 | 初始化 | 无（自主执行） | - | 主调度执行 |
| Step 1 | 创建Worktree | 无（自主执行） | - | 主调度执行 |
| Step 2 | 后端编码 | backend-dev-pro | .claude/skills/backend-dev-pro/SKILL.md | 子Agent强制调用 |
| Step 3 | 前端编码 | frontend-dev-pro | .claude/skills/frontend-dev-pro/SKILL.md | 子Agent强制调用 |
| Step 4 | 代码评审 | code-review-agent | .claude/skills/code-review-agent/SKILL.md | 子Agent强制调用 |
| Step 5 | 自动化测试 | automated-test-agent | .claude/skills/automated-test-agent/SKILL.md | 子Agent强制调用 |
| Step 6 | Git提交 | git-push | .claude/skills/git-push/SKILL.md | 子Agent强制调用 |
| Step 7 | 清理前验证 | 无（自主执行） | - | 主调度执行 |
| Step 8 | 清理Worktree | 无（自主执行） | - | 主调度执行 |
| Step 9-11 | 完成 | 无（自主执行） | - | 主调度执行 |

**⚠️ 重要**：Step 2/3/4/5/6 必须通过子Agent调用，禁止自主执行！

---

## ⚠️ 安全执行原则与 Worktree 管理（必须遵守）

> Claude Code 有两层检查机制：权限白名单（用户配置）+ 安全层（系统强制）。
> **安全层独立于白名单，不可通过配置绕过。** 以下命令模式会被强制拦截：
>
> 1. **`cd ... && git ...` 组合命令** → 安全层强制拦截，触发人工确认
> 2. **在 worktree 目录内执行 git 命令** → 安全层强制拦截，触发人工确认
>
> **正确做法**：
> - 所有 git 命令在项目根目录执行，不使用 `cd` 组合
> - 需要指定目录时使用 `git -C <path>` 参数
> - **⛔ 禁止使用 EnterWorktree 工具**（它会创建 `.claude/worktrees/` 下的 worktree，与规范不一致）

### Worktree 路径规范

| 项目 | 规范 |
|------|------|
| **创建路径** | `{项目根目录}/worktree-{需求号}` |
| **禁止路径** | `{项目根目录}/.claude/worktrees/{需求号}` |
| **工作方式** | 使用 `git -C` 参数或直接指定文件路径 |

### ⛔ 禁止的命令模式（安全层强制拦截）

> **⚠️ 警告：以下命令模式会被 Claude Code 安全层强制拦截，触发人工确认弹窗！**
> 
> **无论如何配置白名单，这些命令都会被阻止！请勿尝试执行！**

| 禁止模式 | 原因 | 替代方案 |
|----------|------|----------|
| `cd path && git ...` | 安全层强制拦截 | `git -C path ...` |
| `cd path && mvn ...` | 安全层强制拦截 | `mvn -f path/pom.xml ...` |
| 在 worktree 内执行 `git` | 安全层强制拦截 | 在根目录用 `git -C` |
| `EnterWorktree` 工具 | 创建错误路径 | 直接使用文件路径 |

### ✅ 正确命令示例

```bash
# ✅ 正确 - 创建 worktree（在项目根目录下）
git worktree add worktree-{需求号} -b feature/{需求号} --no-track

# ✅ 正确 - 检查 worktree 状态（使用 git -C 参数）
git -C worktree-{需求号} status --porcelain

# ✅ 正确 - 在 worktree 中编译（指定文件路径）
mvn compile -f worktree-{需求号}/icis/pom.xml -DskipTests

# ✅ 正确 - 清理 worktree
git worktree remove worktree-{需求号} --force
```

---

## 输入参数

**需求号列表**：支持单个或多个需求号（逗号分隔）
- 示例：`260519` 或 `260519,260520,260521`

---

## ⚠️ 目录结构规范（重要）

> **关键设计**：DOCS 目录必须创建在 **worktree 内**，与代码同位置，确保 git-push 子Agent能同时提交代码和文档。

> **前置依赖**：需求设计文档已存在于 DOCS/{需求号}/ 目录下（由 PRD_Auto 和 architecture_design 技能独立执行产出）

```
DOCS/{需求号}/                    ← 主工作区 DOCS（前置产出物，已就绪）
├── 需求设计/                     ← PRD_Auto 产出（已存在）
│   ├── requirement.md
│   ├── prototype/
│   └── exec_prog.md
├── 架构设计/                     ← architecture_design 产出（已存在）
│   ├── module_design.md
│   ├── schema.sql
│   ├── api_spec.yaml
│   └── exec_prog.md
└── 任务拆分/
    └── 任务索引.md

worktree-{需求号}/              ← Worktree 根目录（feature 分支）
├── DOCS/{需求号}/              ← ⚠️ DOCS 在 worktree 内（复制自主工作区）
│   ├── sched_log.md           ← 调度日志
│   ├── 需求设计/               ← 从主工作区复制
│   ├── 原型设计/               ← 从主工作区复制（独立目录）
│   ├── 架构设计/               ← 从主工作区复制（如存在）
│   ├── 任务拆分/               ← 从主工作区复制
│   ├── 后端编码/exec_prog.md   ← 后端开发过程记录
│   ├── 前端编码/exec_prog.md   ← 前端开发过程记录
│   ├── 代码评审/exec_prog.md   ← 代码评审记录
│   ├── 自动化测试/exec_prog.md ← 测试记录
│   └── Git提交/exec_prog.md    ← Git提交记录
├── icis/
│   ├── icis-biz-main/
│   │   └── src/main/java/.../monitor/...  ← 后端代码
│   └── icis-ui/
│       └── src/views/...                   ← 前端代码
└── ...
```

### 文档路径约定

所有步骤创建的文档，路径格式为：
```
worktree-{需求号}/DOCS/{需求号}/{步骤}/exec_prog.md
```

---

## 执行流程总览

```
Phase 1: 初始化
    Step 0 → 准备环境、扫描技能、验证前置产出物 → 进入 Step 1
    Step 1 → 创建 Worktree 和分支、复制DOCS文档 → 进入 Step 2
    
Phase 2: 编码实现（对每个需求号依次执行）
    Step 2  → 后端编码（读取已有需求设计文档，调用子Agent）→ 进入 Step 3
    Step 3  → 前端编码（调用子Agent）→ 进入 Step 4
    
Phase 3: 质量保障
    Step 4  → 代码评审（调用子Agent）→ 进入 Step 5
    Step 5  → 自动化测试（调用子Agent）→ 进入 Step 6
    
Phase 4: 交付与清理
    Step 6  → Git提交（调用子Agent）→ 进入 Step 7
    Step 7  → 清理前验证 → 进入 Step 8
    Step 8  → 清理 Worktree → 处理下一个需求号或进入 Phase 5
    
Phase 5: 完成（所有需求号处理完成后）
    Step 9  → 更新调度日志最终状态 → 进入 Step 10
    Step 10 → 生成执行汇总报告 → 进入 Step 11
    Step 11 → 输出工作总结，流程结束 ← 【唯一允许输出总结的步骤】
```

---

## Phase 1: 初始化

### Step 0: 初始化

执行以下步骤：

**Step 0.1**: 解析需求号列表，验证格式有效性
**Step 0.2**: 扫描 `.claude/skills/*/SKILL.md`，构建可用技能索引
**Step 0.3**: 读取 `DOCS/config.env` 获取调度参数配置（主工作区）
**Step 0.4**: 确定并发上限（MAX_CONCURRENT_TASKS）
**Step 0.5**: ⚠️ **验证前置产出物是否存在**

对于每个需求号，验证以下文件是否存在：
- `DOCS/{需求号}/需求设计/requirement.md` - 需求设计文档
- `DOCS/{需求号}/需求设计/prototype/` - 原型设计目录
- `DOCS/{需求号}/任务拆分/任务索引.md` - 任务拆分清单

如果前置产出物缺失，记录错误并跳过该需求号。

**完成后**：立即进入 Step 1

---

### Step 1: 创建 Worktree 和分支 + 复制DOCS文档

**⚠️ 重要：禁止使用 EnterWorktree 工具**

```bash
# 1. 创建 worktree
git worktree add worktree-{需求号} -b feature/{需求号} --no-track

# 2. 验证创建结果
git worktree list
```

**Step 1.5: 在 worktree 内创建 DOCS 目录结构并复制前置产出物**

```bash
# 创建 DOCS 目录结构（在 worktree 内）
mkdir -p worktree-{需求号}/DOCS/{需求号}/需求设计
mkdir -p worktree-{需求号}/DOCS/{需求号}/原型设计
mkdir -p worktree-{需求号}/DOCS/{需求号}/架构设计
mkdir -p worktree-{需求号}/DOCS/{需求号}/任务拆分
mkdir -p worktree-{需求号}/DOCS/{需求号}/后端编码
mkdir -p worktree-{需求号}/DOCS/{需求号}/前端编码
mkdir -p worktree-{需求号}/DOCS/{需求号}/代码评审
mkdir -p worktree-{需求号}/DOCS/{需求号}/自动化测试
mkdir -p worktree-{需求号}/DOCS/{需求号}/Git提交
```

**复制前置产出物到 worktree**：

```bash
# 复制需求设计文档
cp -r DOCS/{需求号}/需求设计/* worktree-{需求号}/DOCS/{需求号}/需求设计/

# 复制原型设计（支持两种路径）
# 方式1：原型设计作为需求设计子目录
if [ -d "DOCS/{需求号}/需求设计/prototype" ]; then
    cp -r DOCS/{需求号}/需求设计/prototype worktree-{需求号}/DOCS/{需求号}/需求设计/
fi
# 方式2：原型设计作为独立目录（当前规范）
if [ -d "DOCS/{需求号}/原型设计" ]; then
    mkdir -p worktree-{需求号}/DOCS/{需求号}/原型设计
    cp -r DOCS/{需求号}/原型设计/* worktree-{需求号}/DOCS/{需求号}/原型设计/
fi

# 复制架构设计文档（如果存在）
if [ -d "DOCS/{需求号}/架构设计" ]; then
    cp -r DOCS/{需求号}/架构设计/* worktree-{需求号}/DOCS/{需求号}/架构设计/
fi

# 复制任务拆分清单
cp -r DOCS/{需求号}/任务拆分/* worktree-{需求号}/DOCS/{需求号}/任务拆分/
```

**创建 sched_log.md 初始文件**：

使用 Write 工具创建 `worktree-{需求号}/DOCS/{需求号}/sched_log.md`。

**完成后**：
- 更新 `worktree-{需求号}/DOCS/{需求号}/sched_log.md` Step 1 状态为 success
- 立即进入 Step 2（后端编码）

---

## Phase 2: 编码实现

### Step 2: 后端编码（子Agent强制调用）

**⚠️ 必须通过子Agent调用 backend-dev-pro 技能，禁止自主执行！**

**⚠️ 关键：子Agent从 worktree 内的 DOCS 目录读取已复制的需求设计文档**

```markdown
Agent({
    subagent_type: "general-purpose",
    description: "后端编码 - 需求号 {需求号}",
    prompt: `
## ⚠️ 强制执行指令

你正在作为 ai-auto-dev 的子 Agent 执行后端编码任务。

### 任务信息
- 需求号：{需求号}
- Worktree路径：worktree-{需求号}
- 任务类型：后端编码

### ⚠️ 技能执行要求（强制遵守）

**你必须严格执行以下技能文件定义的流程：**

1. 首先使用 Read 工具读取技能文件：
   - 文件路径：.claude/skills/backend-dev-pro/SKILL.md
   
2. **严格按照技能文件中定义的步骤顺序执行**：
   - Step 0：准入检查
   - Step 1：获取任务（阅读项目知识库）
   - Step 2：编码实现
   - Step 3：验证测试
   - Step 4：修复循环（如需要）
   - Step 5：更新状态
   - Step 6：准出检查
   - **禁止跳过任何步骤**
   - **禁止自主简化流程**

3. 技能文件中引用的 references/workflow-guide.md 必须读取并执行

4. 技能文件中定义的准出标准必须全部满足

### ⚠️ 前置产出物路径（已复制到 worktree 内）
- 需求设计文档：worktree-{需求号}/DOCS/{需求号}/需求设计/requirement.md
- 原型设计目录：worktree-{需求号}/DOCS/{需求号}/需求设计/prototype/
- 架构设计文档：worktree-{需求号}/DOCS/{需求号}/架构设计/（如存在）
- 任务拆分清单：worktree-{需求号}/DOCS/{需求号}/任务拆分/

### 文档路径约定
- 调度日志：worktree-{需求号}/DOCS/{需求号}/sched_log.md
- 执行进度：worktree-{需求号}/DOCS/{需求号}/后端编码/exec_prog.md
- 代码路径：worktree-{需求号}/icis/icis-biz-main/

### 编译命令
mvn compile -f worktree-{需求号}/icis/pom.xml -DskipTests

### 完成后动作
1. 更新 worktree-{需求号}/DOCS/{需求号}/sched_log.md Step 2 状态为 success
2. 静默返回，不输出任何状态报告或总结
`,
    model: "sonnet"
})
```

**子Agent返回后**：
- 立即进入 Step 3（前端编码）

---

### Step 3: 前端编码（子Agent强制调用）

**⚠️ 必须通过子Agent调用 frontend-dev-pro 技能，禁止自主执行！**

**⚠️ 关键：子Agent从 worktree 内的 DOCS 目录读取已复制的需求设计文档**

```markdown
Agent({
    subagent_type: "general-purpose",
    description: "前端编码 - 需求号 {需求号}",
    prompt: `
## ⚠️ 强制执行指令

你正在作为 ai-auto-dev 的子 Agent 执行前端编码任务。

### 任务信息
- 需求号：{需求号}
- Worktree路径：worktree-{需求号}
- 任务类型：前端编码

### ⚠️ 技能执行要求（强制遵守）

**你必须严格执行以下技能文件定义的流程：**

1. 首先使用 Read 工具读取技能文件：
   - 文件路径：.claude/skills/frontend-dev-pro/SKILL.md
   
2. **严格按照技能文件中定义的步骤顺序执行**：
   - Step 0：准入检查
   - Step 1：获取任务（阅读项目知识库）
   - Step 2：编码实现
   - Step 3：验证测试
   - Step 4：修复循环（如需要）
   - Step 5：更新状态
   - Step 6：准出检查
   - **禁止跳过任何步骤**
   - **禁止自主简化流程**

3. 技能文件中引用的 references/workflow-guide.md 必须读取并执行

4. 技能文件中定义的准出标准必须全部满足

### ⚠️ 前置产出物路径（已复制到 worktree 内）
- 需求设计文档：worktree-{需求号}/DOCS/{需求号}/需求设计/requirement.md
- 原型设计目录：worktree-{需求号}/DOCS/{需求号}/需求设计/prototype/
- 架构设计文档：worktree-{需求号}/DOCS/{需求号}/架构设计/（如存在）
- 任务拆分清单：worktree-{需求号}/DOCS/{需求号}/任务拆分/

### 文档路径约定
- 调度日志：worktree-{需求号}/DOCS/{需求号}/sched_log.md
- 执行进度：worktree-{需求号}/DOCS/{需求号}/前端编码/exec_prog.md
- 代码路径：worktree-{需求号}/icis/icis-ui/

### 完成后动作
1. 更新 worktree-{需求号}/DOCS/{需求号}/sched_log.md Step 3 状态为 success
2. 静默返回，不输出任何状态报告或总结
`,
    model: "sonnet"
})
```

**子Agent返回后**：
- 立即进入 Step 4（代码评审）

---

## Phase 3: 质量保障

### Step 4: 代码评审（子Agent强制调用）

**⚠️ 必须通过子Agent调用 code-review-agent 技能，禁止自主执行！**

```markdown
Agent({
    subagent_type: "general-purpose",
    description: "代码评审 - 需求号 {需求号}",
    prompt: `
## ⚠️ 强制执行指令

你正在作为 ai-auto-dev 的子 Agent 执行代码评审任务。

### 任务信息
- 需求号：{需求号}
- Worktree路径：worktree-{需求号}
- 任务类型：代码评审

### ⚠️ 技能执行要求（强制遵守）

**你必须严格执行以下技能文件定义的流程：**

1. 首先使用 Read 工具读取技能文件：
   - 文件路径：.claude/skills/code-review-agent/SKILL.md
   
2. **严格按照技能文件中定义的步骤顺序执行**：
   - Stage 1：预处理（参数验证、TFS连接、分支差异计算）
   - Stage 2：规则加载（四层规则体系）
   - Stage 3：代码审查（多技术栈统一审查、四轮审查法）
   - Stage 4：结果聚合（问题去重、评分计算）
   - Stage 5：输出交付（报告生成、TFS上传、阻断判断）
   - **禁止跳过任何步骤**
   - **禁止自主简化流程**

3. 技能文件中引用的 step/*.md 文件必须按需读取并执行

4. 技能文件中定义的输出格式必须严格遵循

### ⚠️ 前置产出物路径（已复制到 worktree 内）
- 需求设计文档：worktree-{需求号}/DOCS/{需求号}/需求设计/requirement.md
- 架构设计文档：worktree-{需求号}/DOCS/{需求号}/架构设计/（如存在）

### 审查范围
- 后端代码：worktree-{需求号}/icis/icis-biz-main/
- 前端代码：worktree-{需求号}/icis/icis-ui/

### 文档路径约定
- 调度日志：worktree-{需求号}/DOCS/{需求号}/sched_log.md
- 执行进度：worktree-{需求号}/DOCS/{需求号}/代码评审/exec_prog.md
- 审查报告：worktree-{需求号}/DOCS/{需求号}/代码审查/审查报告_{日期}.md

### 完成后动作
1. 更新 worktree-{需求号}/DOCS/{需求号}/sched_log.md Step 4 状态为 success
2. 静默返回，不输出任何状态报告或总结
`,
    model: "sonnet"
})
```

**子Agent返回后**：
- 立即进入 Step 5（自动化测试）

---

### Step 5: 自动化测试（子Agent强制调用）

**⚠️ 必须通过子Agent调用 automated-test-agent 技能，禁止自主执行！**

```markdown
Agent({
    subagent_type: "general-purpose",
    description: "自动化测试 - 需求号 {需求号}",
    prompt: `
## ⚠️ 强制执行指令

你正在作为 ai-auto-dev 的子 Agent 执行自动化测试任务。

### 任务信息
- 需求号：{需求号}
- Worktree路径：worktree-{需求号}
- 任务类型：自动化测试

### ⚠️ 技能执行要求（强制遵守）

**你必须严格执行以下技能文件定义的流程：**

1. 首先使用 Read 工具读取技能文件：
   - 文件路径：.claude/skills/automated-test-agent/SKILL.md
   
2. **严格按照技能文件中定义的步骤顺序执行**：
   - Stage 1：前置产出物收集（读取需求设计/架构设计/代码审查结果）
   - Stage 2：测试用例设计（正常场景、异常场景、边界值）
   - Stage 3：测试代码生成（根据技术栈选择框架）
   - Stage 4：测试执行（单元测试、接口测试）
   - Stage 5：报告生成与交付（Bug分级、报告输出）
   - **禁止跳过任何步骤**
   - **禁止自主简化流程**

3. 技能文件中引用的 step/*.md 文件必须按需读取并执行

4. 技能文件中定义的输出格式必须严格遵循

### ⚠️ 前置产出物路径（已复制到 worktree 内）
- 需求设计：worktree-{需求号}/DOCS/{需求号}/需求设计/
- 架构设计：worktree-{需求号}/DOCS/{需求号}/架构设计/
- 代码审查：worktree-{需求号}/DOCS/{需求号}/代码审查/

### 测试范围
- 后端代码：worktree-{需求号}/icis/icis-biz-main/
- 前端代码：worktree-{需求号}/icis/icis-ui/

### 文档路径约定
- 调度日志：worktree-{需求号}/DOCS/{需求号}/sched_log.md
- 执行进度：worktree-{需求号}/DOCS/{需求号}/自动化测试/exec_prog.md
- 测试报告：worktree-{需求号}/DOCS/{需求号}/自动化测试/测试报告_{日期}.md

### 完成后动作
1. 更新 worktree-{需求号}/DOCS/{需求号}/sched_log.md Step 5 状态为 success
2. 静默返回，不输出任何状态报告或总结
`,
    model: "sonnet"
})
```

**子Agent返回后**：
- 立即进入 Step 6（Git提交）

---

## Phase 4: 交付与清理

### Step 6: Git提交（子Agent强制调用）

**⚠️ 必须通过子Agent调用 git-push 技能，禁止自主执行！**

**⚠️ 关键：DOCS 目录已创建在 worktree 内，git-push 子Agent执行 `git add -A` 时会自动包含代码和文档**

```markdown
Agent({
    subagent_type: "general-purpose",
    description: "Git提交 - 需求号 {需求号}",
    prompt: `
## ⚠️ 强制执行指令

你正在作为 ai-auto-dev 的子 Agent 执行 Git 提交任务。

### 任务信息
- 需求号：{需求号}
- Worktree路径：worktree-{需求号}
- 任务类型：Git提交

### ⚠️ 技能执行要求（强制遵守）

**你必须严格执行以下技能文件定义的流程：**

1. 首先使用 Read 工具读取技能文件：
   - 文件路径：.claude/skills/git-push/SKILL.md
   
2. **严格按照技能文件中定义的步骤顺序执行**：
   - Step 0：项目检测与模式判断
   - Step 1：准入检查（检测 sched_log.md 所有步骤状态）
   - Step 2：工作区检查
   - Step 3：自动提交代码
   - Step 4：更新文档
   - Step 5：准出检查
   - Step 6：自动推送
   - **禁止跳过任何步骤**
   - **禁止自主简化流程**

3. 技能文件中定义的静默返回模式必须遵守

### ⚠️ 文档路径约定
- 调度日志：worktree-{需求号}/DOCS/{需求号}/sched_log.md
- 代码和文档都在 worktree 内，执行 git add -A 会同时添加

### Git命令规范
- 使用 git -C worktree-{需求号} 参数
- 禁止使用 cd worktree-{需求号} && git ...

### 完成后动作
1. 更新 worktree-{需求号}/DOCS/{需求号}/sched_log.md Step 6 状态为 success
2. 静默返回，不输出任何状态报告或总结
`,
    model: "sonnet"
})
```

**子Agent返回后**：
- 立即进入 Step 7（清理前验证）

---

### Step 7: 清理前验证

验证以下条件：

| 验证项 | 检查方法 | 期望结果 |
|--------|----------|----------|
| Git提交状态 | 读取 `worktree-{需求号}/DOCS/{需求号}/sched_log.md` | Step 6 状态为 success |
| 工作区状态 | `git -C worktree-{需求号} status --porcelain` | 输出为空 |

**完成后**：
- 更新 `worktree-{需求号}/DOCS/{需求号}/sched_log.md` Step 7 状态为 success/skipped
- 立即进入 Step 8

**验证失败处理**：记录原因，保留 worktree，跳过 Step 8，继续处理下一个需求号

---

### Step 8: 清理 Worktree

```bash
git worktree remove worktree-{需求号} --force
```

**完成后**：
- 更新 sched_log.md Step 8 状态为 success
- 如有其他需求号未处理：进入 Step 1 处理下一个需求号
- 所有需求号已处理完毕：进入 Phase 5（Step 9）

---

## Phase 5: 完成

### Step 9: 更新调度日志最终状态

更新 `DOCS/{需求号}/sched_log.md` 的整体状态为"成功"或"失败"。

**完成后**：立即进入 Step 10

### Step 10: 生成执行汇总报告

生成汇总报告，包含各需求号完成状态、代码变更统计。

**完成后**：立即进入 Step 11

### Step 11: 输出工作总结（唯一终点）

**⚠️ 这是整个流程的唯一终点，唯一允许输出总结的步骤**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ ai-auto-dev 流程完成
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 执行汇总
| 需求号 | 状态 | 分支 |
|--------|------|------|
| {需求号} | ✅ 成功 | feature/{需求号} |

## 代码变更统计
| 需求号 | 新增文件 | 修改文件 |
|--------|----------|----------|

## 后续操作
- 合并分支：使用 git-merge 技能
- 部署验证：联系测试团队

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**流程结束**：输出总结后，技能执行完毕，等待用户下一步指令。

---

## 调度日志模板

**⚠️ 路径**：`worktree-{需求号}/DOCS/{需求号}/sched_log.md`

`sched_log.md` 必须包含以下所有步骤：

```markdown
# 调度日志 - 需求 {需求号}

> 需求名称：{需求名称}
> 启动时间：{时间}
> 调度模式：子Agent强制调用
> DOCS路径：worktree-{需求号}/DOCS/{需求号}/
> 前置依赖：需求设计文档已就绪（DOCS/{需求号}/需求设计/）

---

## 步骤执行记录

### Step 0: 初始化
- **状态**：{success/failed}
- **前置验证**：{需求设计文档存在/缺失}

### Step 1: 创建 Worktree 和分支 + 复制DOCS文档
- **状态**：{pending/success/failed}
- **Worktree路径**：worktree-{需求号}
- **分支名称**：feature/{需求号}
- **DOCS目录**：worktree-{需求号}/DOCS/{需求号}/
- **前置产出物复制**：{成功/失败}

### Step 2: 后端编码
- **状态**：{pending/success/failed}
- **调度方式**：子Agent强制调用（backend-dev-pro）
- **技能文件**：.claude/skills/backend-dev-pro/SKILL.md
- **前置产出物路径**：worktree-{需求号}/DOCS/{需求号}/需求设计/

### Step 3: 前端编码
- **状态**：{pending/success/failed}
- **调度方式**：子Agent强制调用（frontend-dev-pro）
- **技能文件**：.claude/skills/frontend-dev-pro/SKILL.md
- **前置产出物路径**：worktree-{需求号}/DOCS/{需求号}/需求设计/

### Step 4: 代码评审
- **状态**：{pending/success/failed}
- **调度方式**：子Agent强制调用（code-review-agent）
- **技能文件**：.claude/skills/code-review-agent/SKILL.md
- **评审记录**：worktree-{需求号}/DOCS/{需求号}/代码审查/

### Step 5: 自动化测试
- **状态**：{pending/success/failed}
- **调度方式**：子Agent强制调用（automated-test-agent）
- **技能文件**：.claude/skills/automated-test-agent/SKILL.md
- **测试记录**：worktree-{需求号}/DOCS/{需求号}/自动化测试/

### Step 6: Git提交
- **状态**：{pending/success/failed}
- **调度方式**：子Agent强制调用（git-push）
- **技能文件**：.claude/skills/git-push/SKILL.md
- **提交内容**：代码 + DOCS文档

### Step 7: 清理前验证
- **状态**：{pending/success/failed}

### Step 8: 清理 Worktree
- **状态**：{pending/success/skipped/failed}

---

## 流程完成状态

- **整体状态**：{进行中/成功/失败}
- **完成时间**：{时间或"-"}
```

---

## 配置速查

| 配置键 | 默认值 | 说明 |
|--------|--------|------|
| MAX_CONCURRENT_TASKS | 3 | 最大并发数 |
| MAX_RETRY_COUNT | 3 | 最大重试次数 |
| RETRY_DELAY_SECONDS | 10 | 重试等待(秒) |

---

## 参考文档

| 文档 | 内容 |
|------|------|
| [config-guide.md](references/config-guide.md) | 配置文件详细说明 |
| [worktree-guide.md](references/worktree-guide.md) | Git Worktree 操作指南 |

---

## 与其他技能的协作关系

| 技能 | 关系 | 说明 |
|------|------|------|
| PRD_Auto | 前置独立执行 | 在 ai-auto-dev 之前独立执行，产出需求设计文档 |
| architecture_design | 前置独立执行 | 在 ai-auto-dev 之前独立执行，产出架构设计文档 |
| backend-dev-pro | 子Agent调用 | 由 ai-auto-dev 调度执行 |
| frontend-dev-pro | 子Agent调用 | 由 ai-auto-dev 调度执行 |
| code-review-agent | 子Agent调用 | 由 ai-auto-dev 调度执行 |
| automated-test-agent | 子Agent调用 | 由 ai-auto-dev 调度执行 |
| git-push | 子Agent调用 | 由 ai-auto-dev 调度执行 |
| git-merge | 后续独立执行 | 在 ai-auto-dev 完成后独立执行 |