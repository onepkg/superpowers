# Worktree Rototill：检测与延迟处理 (Detect-and-Defer)

**日期：** 2026-04-06
**状态：** 草案 (Draft)
**工单：** PRI-974
**取代：** PRI-823 (Codex App 兼容性)

## 问题

Superpowers 在工作区管理方面有很强的意见导向——特定路径 (`.worktrees/<branch>`)、特定命令 (`git worktree add`)、特定清理方式 (`git worktree remove`)。与此同时，Claude Code、Codex App、Gemini CLI 和 Cursor 都提供了原生的工作区支持，带有各自的路径、生命周期管理和清理机制。

这导致了三种故障模式：

1. **重复** — 在 Claude Code 上，该 skill 做的已经是 `EnterWorktree`/`ExitWorktree` 的功能
2. **冲突** — 在 Codex App 上，该 skill 试图在已经被管理的 worktree 内部创建 worktree
3. **幽灵状态** — skill 在 `.worktrees/` 下创建的 worktree 对 harness 不可见；harness 在 `.claude/worktrees/` 下创建的 worktree 对 skill 不可见

对于没有原生支持的工作环境（Codex CLI、OpenCode、Copilot standalone），superpowers 填补了真正的空白。这个 skill 不应该消失——而是应当在原生支持存在时主动让路。

## 目标

1. 当存在原生 harness 工作区系统时，优先交给它们处理
2. 继续为缺少工作区支持的 harness 提供 worktree 支持
3. 修复完成开发分支时的三个已知 Bug（#940、#999、#238）
4. 将 worktree 创建改为可选而非强制（#991）
5. 将硬编码的 `CLAUDE.md` 引用替换为平台中立的语言（#1049）

## 非目标

- 每个 worktree 的环境约定（`.worktree-env.sh`、端口偏移）—— 第四阶段
- 用于路径强制执行的 PreToolUse 钩子 —— 第四阶段
- 多仓库 worktree 文档 —— 第四阶段
- 针对 worktree 的 brainstorming 检查清单变更 —— 第四阶段
- `.superpowers-session.json` 元数据追踪（PR #997 的想法很有趣，但 v1 不需要）
- 将钩子符号链接到 worktree 中（PR #965 的想法，属于独立问题）

## 设计原则

### 检测状态，而非平台

使用 `GIT_DIR != GIT_COMMON` 来判断"我是否已经在 worktree 中？"，而不是通过嗅探环境变量来识别 harness。这是一个稳定的 git 原语（自 git 2.5，2015 年起），在所有 harness 上通用，且随着新 harness 的出现无需任何维护。

### 声明式意图，规定性回退

该 skill 描述目标（"确保工作在隔离的工作区中发生"），并在可用时优先使用原生工具。仅当 harness 没有原生 worktree 支持时，才规定使用特定的 git 命令作为回退方案。第 1a 步优先，并明确命名原生工具（`EnterWorktree`、`WorktreeCreate`、`/worktree`、`--worktree`）；第 1b 步次之，使用 git 回退方案。最初的规范将第 1a 步保持抽象（"你了解自己的工具集"），但 TDD 证明，当第 1a 步过于模糊时，代理会锚定在第 1b 步的具体命令上。因此需要明确的工具命名和授权同意桥接才能使偏好选择可靠。

### 基于来源的所有权

谁创建了 worktree，谁就负责其清理。如果是 harness 创建的，superpowers 不干预。如果是 superpowers 创建的（通过 git 回退），由 superpowers 清理。判断依据：如果 worktree 位于 `.worktrees/` 或 `~/.config/superpowers/worktrees/` 下，则 superpowers 拥有所有权。其他任何路径（`.claude/worktrees/`、`~/.codex/worktrees/`、`.gemini/worktrees/`）均属于 harness。

## 设计

### 1. `using-git-worktrees` SKILL.md 重写

该 skill 在创建步骤之前新增三个步骤，并简化了创建流程。

#### 第 0 步：检测现有隔离

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
```

三种结果：

| 条件 | 含义 | 操作 |
|-----------|---------|--------|
| `GIT_DIR == GIT_COMMON` | 普通仓库检出 | 继续执行第 0.5 步 |
| `GIT_DIR != GIT_COMMON`，已命名分支 | 已在链接的 worktree 中 | 跳至第 3 步（项目设置）。报告："已在 `<path>` 的 `<name>` 分支上的隔离工作区中。" |
| `GIT_DIR != GIT_COMMON`，分离 HEAD | 外部管理的 worktree（例如 Codex App 沙箱） | 跳至第 3 步。报告："已在 `<path>` 的隔离工作区中（分离 HEAD，外部管理）。" |

第 0 步不关心谁创建了 worktree 或正在运行哪个 harness。worktree 就是 worktree，无论来源如何。

**子模块防护：** `GIT_DIR != GIT_COMMON` 在 git 子模块内部也为真。在得出"已在 worktree 中"的结论之前，先检查是否不在子模块中：

```bash
# 如果返回路径，说明在子模块中，而非 worktree
git rev-parse --show-superproject-working-tree 2>/dev/null
```

如果在子模块中，则视为 `GIT_DIR == GIT_COMMON`（继续执行第 0.5 步）。

#### 第 0.5 步：同意请求

当第 0 步发现没有现有的隔离时（`GIT_DIR == GIT_COMMON`），在创建前询问：

> "您是否希望我设置一个隔离的工作区（worktree）？这可以保护您当前的分支免受更改影响。 (y/n)"

如果同意，继续执行第 1 步。如果不同意，就在原地工作——跳过至第 3 步，不创建 worktree。

当第 0 步检测到已有隔离时，此步骤完全跳过（没有必要问已经存在的事情）。

#### 第 1a 步：原生工具（首选）

> 用户已请求隔离的工作区（第 0 步同意）。检查您可用的工具——您是否有 `EnterWorktree`、`WorktreeCreate`、`/worktree` 命令或 `--worktree` 标志？如果有：用户同意创建 worktree 即授权您使用它。立即使用并跳至第 3 步。

使用原生工具后，跳至第 3 步（项目设置）。

**设计说明 —— TDD 修订：** 最初的规范使用了一个故意简短且抽象的第 1a 步（"你了解自己的工具集——skill 不需要命名特定工具"）。TDD 验证推翻了这一点：代理锚定在第 1b 步的具体 git 命令上，忽略了抽象指导（通过率 2/6）。三项更改解决了问题（在 GREEN 和 PRESSURE 测试中达到 50/50 的通过率）：

1. **明确的工具命名** — 通过名称列出 `EnterWorktree`、`WorktreeCreate`、`/worktree`、`--worktree`，将决策从解释（"我是否有原生工具？"）转变为事实查找（"`EnterWorktree` 是否在我的工具列表中？"）。没有这些工具的平台上的代理只需检查，找不到，然后自然过渡到第 1b 步。未观察到误报。
2. **同意桥接** — "用户同意创建 worktree 即授权您使用它"直接解决了 `EnterWorktree` 的工具级防护栏（"仅当用户明确要求时"）。工具描述优先于 skill 指令（Claude Code #29950），因此 skill 必须将用户同意框架为工具所需的授权。
3. **Red Flag 条目** — 在 Red Flags 部分中命名特定的反模式（"在拥有原生 worktree 工具的情况下使用 `git worktree add`——这是第一大错误"）。

文件拆分（将第 1b 步放在单独的 skill 中）经过测试并被证明没有必要。锚定问题是通过第 1a 步文本的质量解决的，而不是通过物理分离 git 命令。包含完整 240 行 skill（所有 git 命令可见）的控制测试以 20/20 通过。

#### 第 1b 步：Git Worktree 回退

当没有原生工具可用时，手动创建 worktree。

**目录选择**（优先级顺序）：
1. 检查是否存在 `.worktrees/` 或 `worktrees/` 目录——如果找到，使用它。如果两者都存在，`.worktrees/` 优先。
2. 检查是否存在 `~/.config/superpowers/worktrees/<project>/` 目录——如果找到，使用它（向后兼容旧版全局路径）。
3. 检查项目的代理指令文件（CLAUDE.md、GEMINI.md、AGENTS.md、.cursorrules 或等效文件）中是否有 worktree 目录偏好。
4. 默认为 `.worktrees/`。

没有交互式目录选择提示。全局路径（`~/.config/superpowers/worktrees/`）不再作为新用户的选择提供，但检测到该位置的现有 worktree 时仍会使用，以保持向后兼容。

**安全检查**（仅限项目本地目录）：

```bash
git check-ignore -q .worktrees 2>/dev/null
```

如果未被忽略，则在继续之前添加到 `.gitignore` 并提交。

**创建：**

```bash
git worktree add "$path" -b "$BRANCH_NAME"
cd "$path"
```

**钩子感知：** Git worktree 不会继承父仓库的钩子目录。通过第 1b 步创建 worktree 后，如果主仓库存在钩子目录，将其符号链接到 worktree 中：

```bash
if [ -d "$MAIN_ROOT/.git/hooks" ]; then
    ln -sf "$MAIN_ROOT/.git/hooks" "$path/.git/hooks"
fi
```

这可以防止在工作迁移到 worktree 时，pre-commit 检查、linter 和其他钩子静默停止。（灵感来自 PR #965。）

**沙箱回退：** 如果 `git worktree add` 因权限错误失败，则视为受限环境。跳过创建，在当前目录中工作，继续执行第 3 步。

**步骤编号说明：** 当前的 skill 有第 1-4 步，为平铺列表。此重新设计使用 0、0.5、1a、1b、3、4。没有第 2 步——它曾是旧的单一"创建隔离工作区"步骤，现已拆分为 1a/1b 结构。实现时应干净地重新编号（例如，0 → "第 0 步：检测"，0.5 → 在第 0 步流程内，1a/1b → "第 1 步"，3 → "第 2 步"，4 → "第 3 步"）或保持当前编号并加注释。由实现者自行选择。

#### 第 3-4 步：项目设置和基线测试（不变）

无论哪个路径创建工作区（第 0 步检测到现有、第 1a 步原生工具、第 1b 步 git 回退，或者根本没有 worktree），执行流程都会汇聚：

- **第 3 步：** 自动检测并运行项目设置（`npm install`、`cargo build`、`pip install`、`go mod download` 等）
- **第 4 步：** 运行测试套件。如果测试失败，报告失败并询问是否继续。

### 2. `finishing-a-development-branch` SKILL.md 重写

完成分支的 skill 新增环境检测功能，并修复三个 Bug。

#### 第 1 步：验证测试（不变）

运行项目的测试套件。如果测试失败，停止。不提供完成选项。

#### 第 1.5 步：检测环境（新增）

重新运行与创建时第 0 步相同的检测：

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
```

三种路径：

| 状态 | 菜单 | 清理 |
|-------|------|---------|
| `GIT_DIR == GIT_COMMON`（普通仓库） | 标准 4 个选项 | 没有要清理的 worktree |
| `GIT_DIR != GIT_COMMON`，已命名分支 | 标准 4 个选项 | 基于来源（见第 5 步） |
| `GIT_DIR != GIT_COMMON`，分离 HEAD | 精简菜单：作为新分支推送并创建 PR、保持现状、丢弃 | 无合并选项（无法从分离 HEAD 合并） |

#### 第 2 步：确定基础分支（不变）

#### 第 3 步：呈现选项

**普通仓库和已命名分支 worktree：**

1. 合并回 `<base-branch>` 本地
2. 推送并创建 Pull Request
3. 保持分支现状（稍后处理）
4. 丢弃此工作

**分离 HEAD：**

1. 作为新分支推送并创建 Pull Request
2. 保持现状（稍后处理）
3. 丢弃此工作

#### 第 4 步：执行选择

**选项 1（本地合并）：**

```bash
# 获取主仓库根目录以确保 CWD 安全（Bug #238 修复）
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"

# 先合并，在删除任何内容前验证成功
git checkout <base-branch>
git pull
git merge <feature-branch>
<run tests>

# 仅在合并成功后：移除 worktree，然后删除分支（Bug #999 修复）
git worktree remove "$WORKTREE_PATH"  # 仅在 superpowers 拥有所有权时
git branch -d <feature-branch>
```

顺序至关重要：合并 → 验证 → 移除 worktree → 删除分支。旧的 skill 在移除 worktree 之前删除了分支（这会失败，因为 worktree 仍然引用该分支）。先移除 worktree 的简单修复也是错误的——如果合并随后失败，工作目录已不存在，更改将丢失。

**选项 2（创建 PR）：**

推送分支，创建 PR。不要清理 worktree——用户需要它来进行 PR 迭代。（Bug #940 修复：删除矛盾的"然后：清理 worktree"的说明。）

**选项 3（保持现状）：** 无操作。

**选项 4（丢弃）：** 需要输入"discard"确认。然后移除 worktree（如果 superpowers 拥有所有权），强制删除分支。

#### 第 5 步：清理（更新）

```
if GIT_DIR == GIT_COMMON:
    # 普通仓库，没有要清理的 worktree
    done

if worktree path is under .worktrees/ or ~/.config/superpowers/worktrees/:
    # Superpowers 创建了它——我们负责清理
    cd to main repo root       # Bug #238 修复
    git worktree remove <path>

else:
    # Harness 创建了它——不干预
    # 如果平台提供了工作区退出工具，使用它
    # 否则，保留 worktree 不动
```

清理仅对选项 1 和 4 执行。选项 2 和 3 始终保留 worktree。（Bug #940 修复。）

**陈旧 worktree 清理：** 执行 `git worktree remove` 后，运行 `git worktree prune` 作为自我修复步骤。Worktree 目录可能被带外删除（例如，通过 harness 清理、手动 `rm` 或 `.claude/` 清理），留下过时的注册信息，导致令人困惑的错误。一行代码，防止静默腐烂。（灵感来自 PR #1072。）

### 3. 集成更新

#### `subagent-driven-development` 和 `executing-plans`

两者目前在集成部分都将 `using-git-worktrees` 列为 REQUIRED。改为：

> `using-git-worktrees` — 确保隔离的工作区（创建或验证现有的）

该 skill 本身现在处理同意（第 0.5 步）和检测（第 0 步），因此调用方 skill 不需要进行门控或提示。

#### `writing-plans`

删除过时的声明"应在专用 worktree 中运行（由 brainstorming skill 创建）"。Brainstorming 是一个设计 skill，不创建 worktree。Worktree 提示在执行时通过 `using-git-worktrees` 处理。

### 4. 平台中立的指令文件引用

所有在 worktree 相关 skill 中硬编码的 `CLAUDE.md` 实例都替换为：

> "您项目的代理指令文件（CLAUDE.md、GEMINI.md、AGENTS.md、.cursorrules 或等效文件）"

这适用于第 1b 步中的目录偏好检查。

## Bug 修复（捆绑）

| Bug | 问题 | 修复 | 位置 |
|-----|---------|-----|----------|
| #940 | 选项 2 的说明说"然后：清理 worktree（第 5 步）"，但快速参考说保留它。第 5 步说"对于选项 1、2、4"，但常见错误说"仅选项 1 和 4。" | 从选项 2 中移除清理。第 5 步仅适用于选项 1 和 4。 | finishing SKILL.md |
| #999 | 选项 1 在移除 worktree 之前删除分支。`git branch -d` 可能失败，因为 worktree 仍然引用该分支。 | 重新排序为：合并 → 验证测试 → 移除 worktree → 删除分支。必须在删除任何内容之前确保合并成功。 | finishing SKILL.md |
| #238 | 如果 CWD 在被移除的 worktree 内部，`git worktree remove` 静默失败。 | 添加 CWD 保护：在执行 `git worktree remove` 前 `cd` 到主仓库根目录。 | finishing SKILL.md |

## 已解决的问题

| Issue | 解决方案 |
|-------|-----------|
| #940 | 直接修复（Bug #940） |
| #991 | 第 0.5 步的选择性同意 |
| #918 | 第 0 步检测 + 第 1.5 步 finishing 检测 |
| #1009 | 由第 1a 步解决——代理使用原生工具（例如 `EnterWorktree`），这些工具在 harness 原生路径下创建。取决于第 1a 步的正常工作；参见风险。 |
| #999 | 直接修复（Bug #999） |
| #238 | 直接修复（Bug #238） |
| #1049 | 平台中立的指令文件引用 |
| #279 | 通过检测-延迟策略解决——原生路径得到尊重，因为我们不覆盖它们 |
| #574 | **延迟。** 本规范中没有任何内容触及 bug 所在的 brainstorming skill。完整修复（在 brainstorming 的检查清单中添加 worktree 步骤）属于第四阶段。 |

## 风险

### 第 1a 步是承重假设 —— 已解决

第 1a 步——代理优先使用原生 worktree 工具而非 git 回退——是整个设计赖以生存的基础。如果代理忽略第 1a 步并在具有原生支持的 harness 上回退到第 1b 步，则检测-延迟策略将完全失效。

**状态：** 此风险在实现过程中显现。最初的抽象第 1a 步（"你了解自己的工具集"）在 Claude Code 上以 2/6 的比例失败。TDD 关口按设计发挥作用——它在任何 skill 文件被修改之前捕获了失败，防止了损坏的发布。三次 REFACTOR 迭代确定了根本原因（代理锚定在具体命令上，工具描述防护栏覆盖 skill 指令），并产生了在 GREEN 和 PRESSURE 测试中以 50/50 验证的修复方案。详见上文的第 1a 步设计说明。

**跨平台验证：**

截至 2026-04-06，Claude Code 是唯一具有代理可调用的会话中 worktree 工具（`EnterWorktree`）的 harness。其他所有 harness 要么在代理启动前创建 worktree（Codex App、Gemini CLI、Cursor），要么没有原生 worktree 支持（Codex CLI、OpenCode）。第 1a 步向前兼容：当其他 harness 添加代理可调用的 worktree 工具时，代理将把它们与命名的示例匹配，并在无需更改 skill 的情况下使用它们。

| Harness | 当前 worktree 模型 | Skill 机制 | 已测试 |
|---------|----------------------|-----------------|--------|
| Claude Code | 代理可调用 `EnterWorktree` | 第 1a 步 | 50/50（GREEN + PRESSURE） |
| Codex CLI | 无原生工具（仅 shell） | 第 1b 步 git 回退 | 6/6（`codex exec`） |
| Gemini CLI | 启动时 `--worktree` 标志，无代理工具 | 如果通过标志启动则第 0 步，否则第 1b 步 | 第 0 步：1/1，第 1b 步：1/1（`gemini -p`） |
| Cursor Agent | 面向用户的 `/worktree`，无代理工具 | 如果用户激活则第 0 步，否则第 1b 步 | 第 0 步：1/1，第 1b 步：1/1（`cursor-agent -p`） |
| Codex App | 平台管理，分离 HEAD，无代理工具 | 第 0 步检测现有 | 1/1 模拟 |
| OpenCode | 仅检测（`ctx.worktree`），无代理工具 | 第 1b 步 git 回退 | 未测试（无 CLI 访问权限） |

**剩余风险：**
1. 如果 Anthropic 更改 `EnterWorktree` 的工具描述使其更具限制性（例如，"不要基于 skill 指令使用"），则同意桥接将失效。值得提交一个 issue，请求工具描述容纳 skill 驱动的调用。
2. 当其他 harness 添加代理可调用的 worktree 工具时，它们可能使用不在第 1a 步列表中的名称。应随着新工具的出现更新该列表。通用措辞（"一个 worktree 或工作区隔离工具"）提供了一定的前瞻性覆盖。

### 来源判断依据

`.worktrees/` 或 `~/.config/superpowers/worktrees/` = 我们的，其他所有路径 = 不干预 这个判断依据适用于所有当前的 harness。如果未来的 harness 采用 `.worktrees/` 作为其约定，我们会遇到误报（superpowers 尝试清理 harness 拥有的 worktree）。同样，如果用户在没有 superpowers 的情况下手动运行 `git worktree add .worktrees/experiment`，我们会错误地声称所有权。两者的风险都很低——每个 harness 都使用品牌化路径，且手动创建 `.worktrees/` 的可能性不大——但值得注意。

### 分离 HEAD 的完成操作

针对分离 HEAD worktree 的精简菜单（无合并选项）对于 Codex App 的沙箱模型是正确的。如果用户出于其他原因处于分离 HEAD 状态，精简菜单仍然合理——你确实无法在不先创建分支的情况下从分离 HEAD 合并。

## 实现说明

两个 skill 文件都包含核心步骤之外的部分，需要在实现期间更新：

- **Frontmatter**（`name`、`description`）：更新以反映检测-延迟行为
- **快速参考表格**：重写以匹配新的步骤结构和 Bug 修复
- **常见错误部分**：更新或删除引用旧行为的条目（例如，"跳过 CLAUDE.md 检查"现在已错误）
- **Red Flags 部分**：更新以反映新的优先级（例如，"当第 0 步检测到现有隔离时，切勿创建 worktree"）
- **集成部分**：更新 skill 之间的交叉引用

本规范描述*需更改的内容*；实现计划将指定对这些次要部分的具体编辑。

## 未来工作（不在本规范中）

- **第三阶段剩余部分：** `$TMPDIR` 目录选项（#666）、缓存和环境继承的设置文档（#299）
- **第四阶段：** 用于路径强制执行的 PreToolUse 钩子（#1040）、每个 worktree 的环境约定（#597）、brainstorming 检查清单 worktree 步骤（#574）、多仓库文档（#710）
