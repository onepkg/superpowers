---
name: using-git-worktrees
description: Use when starting feature work that needs isolation from current workspace or before executing implementation plans - ensures an isolated workspace exists via native tools or git worktree fallback
---

# 使用 Git Worktrees

## 概述

确保工作在隔离的工作区中进行。优先使用你平台的原生 worktree 工具。仅当没有原生工具可用时，才回退到手动 git worktrees。

**核心原则：** 首先检测现有的隔离。然后使用原生工具。然后回退到 git。永远不要与 harness 对抗。

**开始时声明：** "我正在使用 using-git-worktrees skill 来设置隔离的工作区。"

## 步骤 0：检测现有隔离

**在创建任何内容之前，检查你是否已经在隔离的工作区中。**

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
```

**子模块防护：** `GIT_DIR != GIT_COMMON` 在 git 子模块内部也为真。在得出"已在 worktree 中"的结论之前，请确认你不在子模块中：

```bash
# If this returns a path, you're in a submodule, not a worktree — treat as normal repo
git rev-parse --show-superproject-working-tree 2>/dev/null
```

**如果 `GIT_DIR != GIT_COMMON`（且不在子模块中）：** 你已经在链接的 worktree 中。跳转到步骤 3（项目设置）。不要创建另一个 worktree。

使用分支状态报告：
- 在分支上："已在分支 `<name>` 的 `<path>` 的隔离工作区中。"
- 分离 HEAD："已在 `<path>` 的隔离工作区中（分离 HEAD，外部管理）。完成时需要创建分支。"

**如果 `GIT_DIR == GIT_COMMON`（或在子模块中）：** 你在正常的仓库检出中。

用户是否已经在你的指令中表明了他们的 worktree 偏好？如果没有，在创建 worktree 之前请求同意：

> "你是否希望我设置一个隔离的 worktree？它可以保护你当前的分支免受更改影响。"

无需询问，尊重任何已有的声明的偏好。如果用户拒绝同意，在原位工作并跳转到步骤 3。

## 步骤 1：创建隔离工作区

**你有两种机制。按此顺序尝试。**

### 1a. 原生 Worktree 工具（首选）

用户已请求隔离工作区（步骤 0 同意）。你是否已经有创建 worktree 的方法？它可能是一个名为 `EnterWorktree`、`WorktreeCreate` 的工具，一个 `/worktree` 命令，或一个 `--worktree` 标志。如果有，使用它并跳转到步骤 3。

原生工具自动处理目录放置、分支创建和清理。在拥有原生工具时使用 `git worktree add` 会创建你的 harness 无法看到或管理的幻影状态。

仅当没有可用的原生 worktree 工具时才继续执行步骤 1b。

### 1b. Git Worktree 回退

**仅在步骤 1a 不适用时使用此方法** — 你没有可用的原生 worktree 工具。使用 git 手动创建 worktree。

#### 目录选择

按此优先级顺序进行。明确的用户偏好始终优先于观察到的文件系统状态。

1. **检查你的指令中是否有声明的 worktree 目录偏好。** 如果用户已经指定了，直接使用，无需询问。

2. **检查现有的项目本地 worktree 目录：**
   ```bash
   ls -d .worktrees 2>/dev/null     # Preferred (hidden)
   ls -d worktrees 2>/dev/null      # Alternative
   ```
   如果找到，使用它。如果两者都存在，`.worktrees` 优先。

3. **检查现有的全局目录：**
   ```bash
   project=$(basename "$(git rev-parse --show-toplevel)")
   ls -d ~/.config/superpowers/worktrees/$project 2>/dev/null
   ```
   如果找到，使用它（与遗留全局路径的向后兼容）。

4. **如果没有其他可用指导**，默认为项目根目录下的 `.worktrees/`。

#### 安全检查（仅项目本地目录）

**在创建 worktree 之前必须验证目录已被忽略：**

```bash
git check-ignore -q .worktrees 2>/dev/null || git check-ignore -q worktrees 2>/dev/null
```

**如果未被忽略：** 添加到 .gitignore，提交更改，然后继续。

**为什么关键：** 防止意外将 worktree 内容提交到仓库。

全局目录（`~/.config/superpowers/worktrees/`）无需验证。

#### 创建 Worktree

```bash
project=$(basename "$(git rev-parse --show-toplevel)")

# Determine path based on chosen location
# For project-local: path="$LOCATION/$BRANCH_NAME"
# For global: path="~/.config/superpowers/worktrees/$project/$BRANCH_NAME"

git worktree add "$path" -b "$BRANCH_NAME"
cd "$path"
```

**沙箱回退：** 如果 `git worktree add` 因权限错误（沙箱拒绝）而失败，告知用户沙箱阻止了 worktree 的创建，你将在当前目录中工作。然后在原位运行设置和基线测试。

## 步骤 3：项目设置

自动检测并运行适当的设置：

```bash
# Node.js
if [ -f package.json ]; then npm install; fi

# Rust
if [ -f Cargo.toml ]; then cargo build; fi

# Python
if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
if [ -f pyproject.toml ]; then poetry install; fi

# Go
if [ -f go.mod ]; then go mod download; fi
```

## 步骤 4：验证干净的基线

运行测试以确保工作区从干净状态开始：

```bash
# Use project-appropriate command
npm test / cargo test / pytest / go test ./...
```

**如果测试失败：** 报告失败，询问是继续还是调查。

**如果测试通过：** 报告就绪。

### 报告

```
Worktree ready at <full-path>
Tests passing (<N> tests, 0 failures)
Ready to implement <feature-name>
```

## 快速参考

| 情况 | 操作 |
|-----------|--------|
| 已在链接的 worktree 中 | 跳过创建（步骤 0） |
| 在子模块中 | 视为正常仓库（步骤 0 防护） |
| 有可用的原生 worktree 工具 | 使用它（步骤 1a） |
| 没有原生工具 | Git worktree 回退（步骤 1b） |
| `.worktrees/` 存在 | 使用它（验证已忽略） |
| `worktrees/` 存在 | 使用它（验证已忽略） |
| 两者都存在 | 使用 `.worktrees/` |
| 两者都不存在 | 检查指令文件，然后默认为 `.worktrees/` |
| 全局路径存在 | 使用它（向后兼容） |
| 目录未被忽略 | 添加到 .gitignore + 提交 |
| 创建时权限错误 | 沙箱回退，在原位工作 |
| 基线测试失败 | 报告失败 + 询问 |
| 没有 package.json/Cargo.toml | 跳过依赖安装 |

## 常见错误

### 与 Harness 对抗

- **问题：** 在平台已经提供隔离的情况下使用 `git worktree add`
- **修复：** 步骤 0 检测现有隔离。步骤 1a 交由原生工具处理。

### 跳过检测

- **问题：** 在现有 worktree 内部创建嵌套的 worktree
- **修复：** 在创建任何内容之前始终运行步骤 0

### 跳过忽略验证

- **问题：** Worktree 内容被跟踪，污染 git status
- **修复：** 在创建项目本地 worktree 之前始终使用 `git check-ignore`

### 假设目录位置

- **问题：** 造成不一致，违反项目惯例
- **修复：** 遵循优先级：现有 > 全局遗留 > 指令文件 > 默认

### 测试失败时继续

- **问题：** 无法区分新错误与预先存在的问题
- **修复：** 报告失败，获得明确许可再继续

## 红旗警示

**绝不：**
- 在步骤 0 检测到现有隔离时创建 worktree
- 在拥有原生 worktree 工具（例如 `EnterWorktree`）时使用 `git worktree add`。这是 #1 错误 — 如果你有它，就使用它。
- 跳过步骤 1a，直接跳到步骤 1b 的 git 命令
- 未验证 worktree 已被忽略就创建（项目本地）
- 跳过基线测试验证
- 在测试失败时不询问就继续

**始终：**
- 首先运行步骤 0 检测
- 优先使用原生工具而非 git 回退
- 遵循目录优先级：现有 > 全局遗留 > 指令文件 > 默认
- 验证项目本地的目录已被忽略
- 自动检测并运行项目设置
- 验证干净的测试基线
