# Superpowers 发行说明

## v5.1.0 (2026-04-30)

### 移除

- **旧版斜杠命令已移除** — `/brainstorm`、`/execute-plan` 和 `/write-plan` 已被移除。它们曾是已弃用的存根，除了告知用户调用相应的 Skill 外不做任何事。请直接调用 `superpowers:brainstorming`、`superpowers:executing-plans` 和 `superpowers:writing-plans`。（#1188）
- **`superpowers:code-reviewer` 命名 agent 已移除** — 该 agent 是插件唯一的命名 agent，仅被两个 skill 使用，而仓库中所有其他的 reviewer/implementer 子 agent 都通过 prompt 模板配合其 skill 调度 `general-purpose`。该 agent 的角色设定和检查清单已合并到 `skills/requesting-code-review/code-reviewer.md` 中，作为一个自包含的 Task 调度模板。调度 `Task (superpowers:code-reviewer)` 的应改为使用 prompt 模板调度 `Task (general-purpose)`。（PR #1299）
- **从 skills 中移除了集成部分** — 这些是 agent 拥有原生 skills 系统之前的遗留内容，对引导没有帮助。

### Worktree Skills 重写

`using-git-worktrees` 和 `finishing-a-development-branch` 现在能检测 agent 是否已在隔离的 worktree 中运行，并优先使用 harness 的原生 worktree 控制，然后再回退到 `git worktree`。行为经过了 TDD 验证，并在五个 harness 上进行了跨平台检查。（PRI-974, PR #1121）

- **环境检测** — 两个 skill 在执行任何操作前都会检查 `GIT_DIR != GIT_COMMON`；如果已在链接的 worktree 中，则完全跳过创建。子模块防护可防止误检测。
- **创建 worktree 前需征得同意** — `using-git-worktrees` 不再隐式创建 worktree；skill 会先询问用户。修复了 #991（subagent-driven-development 之前会在未获同意的情况下自动创建 worktrees）。
- **原生工具优先（步骤 1a）** — 当 harness 暴露自己的 worktree 工具（如 Codex）时，skill 会优先使用它。用户的明确偏好会被尊重。
- **基于来源的清理** — `finishing-a-development-branch` 仅清理 `.worktrees/` 内的 worktrees（由 superpowers 创建）；之外的内容保持不变。修复了 #940（选项 2 之前错误地清理了 worktrees）、#999（合并后移除的顺序问题）和 #238（执行 `git worktree remove` 前先 `cd` 到仓库根目录）。
- **分离 HEAD 处理** — 当没有要合并的分支时，完成菜单会缩减为两个选项。
- **Skill 示例中的硬编码 `/Users/jesse` 路径**已替换为通用占位符。（#858, PR #1122）

### AI Agent 贡献者指南

`CLAUDE.md`（软链接到 `AGENTS.md`）顶部新增了两个直接面向 AI agent 的部分。对仓库最后 100 个已关闭 PR 的审计显示，94% 的拒绝率是由 AI 生成的 slop 导致的：agent 未阅读 PR 模板、提交重复 PR、捏造问题描述，或将 fork 或特定领域的更改推送到上游。

- **提交前检查清单** — 阅读 PR 模板、搜索现有 PR、确认问题是真实存在的、确认更改属于核心功能，以及在提交前向人类伙伴展示完整的 diff。
- **我们不会接受的内容** — 第三方依赖、对 skill 内容的"合规性"重写、项目特定配置、批量 PR、推测性修复、特定领域 skill、fork 特定更改、捏造内容和捆绑的不相关更改。
- **新的 Harness PR 需要会话记录** — 过去大多数新的 harness 集成只是在复制 skill 文件或用 `npx skills` 包装，而不是在会话启动时加载 `using-superpowers` 引导程序。现在需要验收测试（"Let's make a react todo list" 在全新会话中必须自动触发 `brainstorming`）和完整的会话记录。

### Codex 插件镜像工具

新增的 `sync-to-codex-plugin` 脚本将 superpowers 镜像到 OpenAI Codex 插件市场中，作为 `prime-radiant-inc/openai-codex-plugins`。路径和用户无关，任何团队成员都可以运行。（PR #1165）

- 每次运行都将 fork 全新克隆到临时目录中，原地重新生成覆盖层，并打开一个 PR；从脚本自身位置自动检测上游，并预检 `rsync`/`git`/`gh auth`/`python3`。
- `--bootstrap` 标志用于首次设置；`EXCLUDES` 模式锚定到源根目录；排除 `assets/`。
- 镜像 `CODE_OF_CONDUCT.md`；移除 `agents/openai.yaml` 覆盖层。
- 在镜像的 `plugin.json` 中植入 `interface.defaultPrompt`。（PR #1180，作者 @arittr）
- Codex 插件文件提交到源仓库，以便同步脚本使用规范版本；Codex 市场元数据得以保留。

### OpenCode

- **引导内容在模块级别缓存** — `getBootstrapContent()` 在每一个 agent 步骤中都会调用 `fs.existsSync` + `fs.readFileSync` + frontmatter 正则（`experimental.chat.messages.transform` 钩子在 OpenCode 的 agent 循环的每一步中都会触发）。现在只读取一次，在会话生命周期内缓存，对文件缺失的情况使用 null 哨兵。15 个回归测试涵盖了缓存行为、fs 调用次数、注入防护、文件缺失哨兵和缓存重置。（修复 #1202）
- **集成测试已现代化**。
- **安装注意事项已在 README 中阐明**。

### 代码审查整合

`requesting-code-review` 现在是自包含的：角色设定、检查清单和调度模板位于 `skills/requesting-code-review/code-reviewer.md` 中，并且该 skill 直接调度 `Task (general-purpose)`。（PR #1299）

- **单一事实来源** — 之前同时存在于 `agents/code-reviewer.md` 和 skill 占位模板中（并独立漂移）的角色设定/检查清单现在是一个文件。
- **`subagent-driven-development` 也跟随变更** — 其 `code-quality-reviewer-prompt.md` 现在调度 `Task (general-purpose)` 而不是命名 agent。
- **添加了行为测试** — `tests/claude-code/test-requesting-code-review.sh` 在一个小项目中植入真实 bug（SQL 注入、明文密码处理、凭据日志记录），并断言被调度的 reviewer 能够以关键/重要级别标记每一个植入的问题，并拒绝批准该 diff。
- **Codex 和 Copilot 的权宜之计文档已精简** — `references/codex-tools.md` 和 `references/copilot-tools.md` 中的"命名 agent 调度"部分记录了如何将命名 agent 扁平化为通用调度。由于不再有命名 agent 发布，该权宜之计已无必要；这两个部分已被移除。

### Subagent-Driven Development

- **不再每 3 个任务暂停一次** — `requesting-code-review` 中的"每批（3 个任务）后审查"节奏（最初用于 `executing-plans`）泄漏到了 `subagent-driven-development` 中。已替换为"每个任务或自然检查点"加上明确的连续执行指令。
- **SDD 集成测试现在会执行其断言** — 三个独立的 bug 导致测试在打印任何验证结果前静默退出：工作目录路径中未解析的 `..` 段、`set -euo pipefail` 与 `find | sort | head -1` 的交互问题（SIGPIPE 杀死了生产者进程）、以及 `claude -p` 调用中缺少 `--plugin-dir` 导致测试加载已安装的插件而不是工作树。所有三个问题已修复；现在六个验证测试确实在真实的端到端 SDD 运行中执行。

### Cursor

- **Windows SessionStart 钩子**通过 `run-hook.cmd` 路由，而不是直接调用无扩展名的 `session-start` 脚本。修复了 Windows 在编辑器中打开该文件而不是执行它的问题。还从 `hooks-cursor.json` 中移除了意外的 UTF-8 BOM。

### Gemini CLI

- **子 agent 调度映射** — Gemini 的 `Task` 调度现在映射到 `@agent-name` / `@generalist`，并记录了并行子 agent 调度用于独立任务。

### Skills

- **术语清理** — 跨 skill 内容的术语清理。

### 文档与安装

- **Factory Droid 安装说明**已添加到 README。
- **README 中的快速开始安装链接**。（PR #1293，作者 @arittr）
- **Codex 插件安装指南**已更新。（PR #1288，作者 @arittr）
- **Codex `wait` 映射**已在工具参考中修正为 `wait_agent`。
- **安装顺序**已重新整理；Codex 安装说明已清理。
- **移除了残留的 `CHANGELOG.md`**，改为以 `RELEASE-NOTES.md` 作为单一来源。（PR #1163，作者 @shaanmajid）
- **Discord 邀请链接**已修复；在社区部分添加了发布公告链接和详细的 Discord 描述。

### 社区

- @shaanmajid — 移除残留的 `CHANGELOG.md`（PR #1163）
- @arittr — README 快速开始安装链接（#1293）、Codex 插件安装指南（#1288）、`sync-to-codex-plugin` `interface.defaultPrompt` 植入（#1180）

## v5.0.7 (2026-03-31)

### GitHub Copilot CLI 支持

- **SessionStart 上下文注入** — Copilot CLI v1.0.11 增加了对 sessionStart 钩子输出中 `additionalContext` 的支持。session-start 钩子现在检测 `COPILOT_CLI` 环境变量，并输出 SDK 标准的 `{ "additionalContext": "..." }` 格式，为 Copilot CLI 用户在会话启动时提供完整的 superpowers 引导程序。（原始修复由 @culinablaz 在 PR #910 中完成）
- **工具映射** — 添加了 `references/copilot-tools.md`，包含完整的 Claude Code 到 Copilot CLI 工具等价表
- **Skill 和 README 更新** — 在 `using-superpowers` skill 的平台说明和 README 安装部分添加了 Copilot CLI

### OpenCode 修复

- **Skills 路径一致性** — 引导文本不再宣传与运行时路径不匹配的误导性 `configDir/skills/superpowers/` 路径。agent 应使用原生的 `skill` 工具，而不是按路径导航到文件。测试现在使用从单一事实来源派生的统一路径。（#847, #916）
- **引导作为用户消息** — 将引导注入从 `experimental.chat.system.transform` 移至 `experimental.chat.messages.transform`，将其附加到第一条用户消息之前而不是添加一条系统消息。避免了每轮重复系统消息导致的 token 膨胀（#750），并修复了与 Qwen 及其他因多条系统消息而出错的模型的兼容性（#894）。

## v5.0.6 (2026-03-24)

### 内联自审取代子 Agent 审查循环

子 agent 审查循环（调度一个全新的 agent 来审查计划/规格说明）使执行时间翻倍（约 25 分钟的开销），而未能在可测量的范围内提高计划质量。跨 5 个版本、每个版本 5 次试验的回归测试显示，无论审查循环是否运行，质量评分都相同。

- **brainstorming** — 将规格说明审查循环（子 agent 调度 + 3 次迭代上限）替换为内联的规格说明自审清单：占位符检查、内部一致性、范围检查、歧义检查
- **writing-plans** — 将计划审查循环（子 agent 调度 + 3 次迭代上限）替换为内联的自审清单：规格覆盖、占位符检查、类型一致性
- **writing-plans** — 添加了明确的"无占位符"部分，定义了计划失败的情形（TBD、模糊描述、未定义的引用、"类似于任务 N"）
- 自审每次运行可在约 30 秒内捕获 3-5 个真实 bug，而不是约 25 分钟，缺陷率与子 agent 方法相当

### Brainstorm Server

- **会话目录重构** — brainstorm server 会话目录现在包含两个同级子目录：`content/`（提供给浏览器的 HTML 文件）和 `state/`（事件、server-info、pid、日志）。以前，服务器状态和用户交互数据与提供的内容存储在一起，可通过 HTTP 访问。`screen_dir` 和 `state_dir` 路径都包含在 server-started JSON 中。（由 吉田仁 报告）

### Bug 修复

- **Owner-PID 生命周期修复** — brainstorm server 的 owner-PID 监控存在两个 bug，导致在 60 秒内错误关闭：(1) 跨用户 PID（Tailscale SSH 等）的 EPERM 被当作"进程已死"处理，(2) 在 WSL 上，祖父母 PID 解析为一个短命的子进程，在第一次生命周期检查之前就已退出。已通过将 EPERM 视为"存活"并在启动时验证 owner PID 来修复——如果它已经死亡，则禁用监控，服务器依赖 30 分钟空闲超时。这也移除了 `start-server.sh` 中 Windows/MSYS2 特定的例外，因为服务器现在可以通用处理。（#879）
- **writing-skills** — 纠正了关于 SKILL.md frontmatter "只支持两个字段"的错误说法；现在改为"两个必填字段"，并链接到 agentskills.io 规范以查看所有支持的字段（PR #882，作者 @arittr）

### Codex App 兼容性

- **codex-tools** — 添加了命名 agent 调度映射，记录了如何将 Claude Code 的命名 agent 类型转换为 Codex 的 `spawn_agent` 搭配 worker 角色（PR #647，作者 @arittr）
- **codex-tools** — 为 worktree 感知的 skill 添加了环境检测和 Codex App 完成部分（由 @arittr 贡献）
- **设计规格** — 添加了 Codex App 兼容性设计规格（PRI-823），涵盖只读环境检测、worktree 安全的 skill 行为和沙箱回退模式（由 @arittr 贡献）

## v5.0.5 (2026-03-17)

### Bug 修复

- **Brainstorm server ESM 修复** — 将 `server.js` 重命名为 `server.cjs`，以便 brainstorming 服务器在 Node.js 22+ 上正确启动，其中根目录 `package.json` 的 `"type": "module"` 导致 `require()` 失败。（PR #784，作者 @sarbojitrana，修复 #774, #780, #783）
- **Brainstorm owner-PID 在 Windows 上** — 在 Windows/MSYS2 上跳过 PID 生命周期监控，因为 PID 命名空间对 Node.js 不可见，防止服务器在 60 秒后自行终止。（#770，文档来自 PR #768，作者 @lucasyhzlu-debug）
- **stop-server.sh 可靠性** — 在报告成功之前验证服务器进程确实已终止。SIGTERM + 2 秒等待 + SIGKILL 后备。（#723）

### 变更

- **执行交接** — 在计划编写后恢复用户对子 agent 驱动和内联执行之间的选择。推荐子 agent 驱动，但不再是强制要求。

## v5.0.4 (2026-03-16)

### 审查循环优化

通过消除不必要的审查轮次和收紧审查焦点，大幅减少 token 使用并加快规格和计划的审查速度。

- **单个完整计划审查** — 计划审查者现在一次性审查整个计划，而不是逐块进行。移除了所有与块相关的概念（`## 块 N:` 标题、1000 行块限制、逐块调度）。
- **提高了阻塞问题的标准** — 规格和计划审查者的 prompt 现在都包含一个"校准"部分：仅标记那些会在实施过程中引起实际问题的内容。轻微的措辞、风格偏好和格式问题不应阻止批准。
- **减少了最大审查迭代次数** — 规格和计划审查循环均从 5 次减少到 3 次。如果审查者校准得当，3 轮就足够了。
- **精简了审查者检查清单** — 规格审查者从 7 类缩减到 5 类；计划审查者从 7 类缩减到 4 类。移除了侧重于格式的检查（任务语法、块大小），转而关注实质内容（可构建性、规格对齐）。

### OpenCode

- **一行安装插件** — OpenCode 插件现在通过 `config` 钩子自动注册 skills 目录。无需符号链接或 `skills.paths` 配置。安装只需在 `opencode.json` 中添加一行。（PR #753）
- **添加了 `package.json`**，以便 OpenCode 可以从 git 将 superpowers 作为 npm 包安装。

### Bug 修复

- **验证服务器确实已停止** — `stop-server.sh` 现在在报告成功之前确认进程已终止。SIGTERM + 2 秒等待 + SIGKILL 后备。如果进程仍然存活则报告失败。（PR #751）
- **通用 agent 语言** — brainstorm 伴侶等待页面现在显示"the agent"而不是"Claude"。

## v5.0.3 (2026-03-15)

### Cursor 支持

- **Cursor 钩子** — 添加了 `hooks/hooks-cursor.json`，采用 Cursor 的 camelCase 格式（`sessionStart`、`version: 1`），并更新了 `.cursor-plugin/plugin.json` 以引用它。修复了 `session-start` 中的平台检测，使其首先检查 `CURSOR_PLUGIN_ROOT`（Cursor 也可能设置 `CLAUDE_PLUGIN_ROOT`）。（基于 PR #709）

### Bug 修复

- **停止在 `--resume` 时触发 SessionStart 钩子** — 启动钩子会在恢复的会话中重新注入上下文，而这些会话的对话历史中已有该上下文。钩子现在仅在 `startup`、`clear` 和 `compact` 时触发。
- **Bash 5.3+ 钩子挂起** — 在 `hooks/session-start` 中将 heredoc（`cat <<EOF`）替换为 `printf`。修复了 macOS 上使用 Homebrew bash 5.3+ 时由 bash 回归导致的 heredoc 中大变量扩展引起的无限挂起。（#572, #571）
- **POSIX 安全的钩子脚本** — 在 `hooks/session-start` 中将 `${BASH_SOURCE[0]:-$0}` 替换为 `$0`。修复了 Ubuntu/Debian 上 `/bin/sh` 为 dash 时出现的"Bad substitution"错误。（#553）
- **可移植的 shebangs** — 将所有 shell 脚本中的 `#!/bin/bash` 替换为 `#!/usr/bin/env bash`。修复了在 NixOS、FreeBSD 以及使用 Homebrew bash 的 macOS 上的执行问题，这些环境中 `/bin/bash` 已过时或缺失。（#700）
- **Windows 上的 Brainstorm 服务器** — 自动检测 Windows/Git Bash（`OSTYPE=msys*`、`MSYSTEM`）并切换到前台模式，修复了由 `nohup`/`disown` 进程回收引起的静默服务器失败。（#737）
- **Codex 文档修复** — 在 Codex 文档中将已弃用的 `collab` 标志替换为 `multi_agent`。（PR #749）

## v5.0.2 (2026-03-11)

### 零依赖 Brainstorm 服务器

**移除了所有供应的 node_modules — server.js 现在完全自包含**

- 将 Express/Chokidar/WebSocket 依赖替换为使用内置 `http`、`fs` 和 `crypto` 模块的零依赖 Node.js 服务器
- 移除了约 1,200 行供应的 `node_modules/`、`package.json` 和 `package-lock.json`
- 自定义 WebSocket 协议实现（RFC 6455 帧、ping/pong、正确的关闭握手）
- 原生的 `fs.watch()` 文件监视取代 Chokidar
- 完整的测试套件：HTTP 服务、WebSocket 协议、文件监视和集成测试

### Brainstorm 服务器可靠性

- **空闲 30 分钟后自动退出** — 当没有客户端连接时服务器关闭，防止孤儿进程
- **所有者进程跟踪** — 服务器监视父 harness PID，当所属会话结束时退出
- **存活检查** — skill 在重用现有实例前验证服务器是否响应
- **编码修复** — 在提供的 HTML 页面上添加了正确的 `<meta charset="utf-8">`

### 子 Agent 上下文隔离

- 所有委派 skill（brainstorming、dispatching-parallel-agents、requesting-code-review、subagent-driven-development、writing-plans）现在都包含上下文隔离原则
- 子 agent 只接收它们需要的上下文，防止上下文窗口污染

## v5.0.1 (2026-03-10)

### Agentskills 合规

**Brainstorm-server 移入 skill 目录**

- 根据 [agentskills.io](https://agentskills.io) 规范，将 `lib/brainstorm-server/` 移至 `skills/brainstorming/scripts/`
- 所有 `${CLAUDE_PLUGIN_ROOT}/lib/brainstorm-server/` 引用已替换为相对路径 `scripts/`
- Skills 现在完全跨平台可移植 — 无需特定平台的环境变量来定位脚本
- 移除了 `lib/` 目录（曾是最后剩余的内容）

### 新功能

**Gemini CLI 扩展**

- 通过仓库根目录的 `gemini-extension.json` 和 `GEMINI.md` 提供原生 Gemini CLI 扩展支持
- `GEMINI.md` 在会话启动时 @imports `using-superpowers` skill 和工具映射表
- Gemini CLI 工具映射参考（`skills/using-superpowers/references/gemini-tools.md`）— 将 Claude Code 工具名称（Read、Write、Edit、Bash 等）翻译为 Gemini CLI 的等效名称（read_file、write_file、replace 等）
- 记录了 Gemini CLI 的局限性：无子 agent 支持，skills 回退到 `executing-plans`
- 扩展根目录位于仓库根目录以实现跨平台兼容性（避免 Windows 符号链接问题）
- 安装说明已添加到 README

### 改进

**多平台 Brainstorm 服务器启动**

- visual-companion.md 中的各平台启动说明：Claude Code（默认模式）、Codex（通过 `CODEX_CI` 自动前台）、Gemini CLI（`--foreground` 搭配 `is_background`），以及其他环境的回退方案
- 服务器现在将启动 JSON 写入 `$SCREEN_DIR/.server-info`，使得 agent 即使 stdout 被后台执行隐藏也能找到 URL 和端口

**Brainstorm 服务器依赖已打包**

- `node_modules` 已供应到仓库中，使得 brainstorm 服务器在全新插件安装后无需在运行时使用 `npm` 即可立即工作
- 从打包的依赖中移除了 `fsevents`（仅 macOS 的原生二进制文件；chokidar 在其缺失时会优雅回退）
- 如果 `node_modules` 缺失，通过 `npm install` 提供后备自动安装

**OpenCode 工具映射修复**

- `TodoWrite` → `todowrite`（之前被错误地映射到 `update_plan`）；已对照 OpenCode 源代码验证

### Bug 修复

**Windows/Linux：单引号破坏 SessionStart 钩子**（#577, #529, #644, PR #585）

- hooks.json 中 `${CLAUDE_PLUGIN_ROOT}` 周围使用单引号在 Windows 上失败（cmd.exe 不识别单引号为路径分隔符）且在 Linux 上失败（单引号阻止变量扩展）
- 修复：将单引号替换为转义双引号 — 在 macOS bash、Windows cmd.exe、Windows Git Bash 和 Linux 上均可工作，无论路径中是否包含空格
- 已在 Windows 11（NT 10.0.26200.0）上使用 Claude Code 2.1.72 和 Git for Windows 验证

**Brainstorming 规格审查循环被跳过**（#677）

- 规格审查循环（调度 spec-document-reviewer 子 agent，迭代直到批准）存在于散文部分"After the Design"中，但检查清单和流程图中缺失
- 由于 agent 跟隨图和检查清单比跟隨散文更可靠，规格审查步骤被完全跳过了
- 已将步骤 7（规格审查循环）添加到检查清单中，并将相应节点添加到 DOT 图中
- 使用 `claude --plugin-dir` 和 `claude-session-driver` 测试：工作线程现在正确调度了审查者

**Cursor 安装命令**（PR #676）

- 修复了 README 中的 Cursor 安装命令：`/plugin-add` → `/add-plugin`（已通过 Cursor 2.5 发布公告确认）

**Brainstorming 中的用户审查关卡**（#565）

- 在规格完成和 writing-plans 交接之间添加了明确的用户审查步骤
- 在开始实施规划之前，用户必须批准规格
- 检查清单、流程图和散文均已更新为新规则

**Session-start 钩子每个平台只发出一次上下文**

- 钩子现在检测它是在 Claude Code 中运行还是在其他平台中运行
- 为 Claude Code 发出 `hookSpecificOutput`，为其他平台发出 `additional_context` — 防止双重上下文注入

**Token 分析脚本中的 lint 修复**

- `tests/claude-code/analyze-token-usage.py` 中 `except:` → `except Exception:`

### 维护

**移除了死代码**

- 删除了 `lib/skills-core.js` 及其测试（`tests/opencode/test-skills-core.js`）— 自 2026 年 2 月起未使用
- 从 `tests/opencode/test-plugin-loading.sh` 中移除了 skills-core 存在性检查

### 社区

- @karuturi — Claude Code 官方市场安装说明（PR #610）
- @mvanhorn — session-start 钩子双发射修复、OpenCode 工具映射修复
- @daniel-graham — 裸 except 的 lint 修复
- PR #585 作者 — Windows/Linux 钩子引号修复

---

## v5.0.0 (2026-03-09)

### 重大变更

**规格和计划目录重构**

- 规格（brainstorming 输出）现在保存到 `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`
- 计划（writing-plans 输出）现在保存到 `docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md`
- 用户对规格/计划位置的偏好会覆盖这些默认值
- 所有内部 skill 引用、测试文件和示例路径均已更新以匹配
- 迁移：根据需要将现有文件从 `docs/plans/` 移动到新位置

**在支持子 agent 的 Harness 上强制使用子 Agent 驱动开发**

Writing-plans 不再提供子 agent 驱动和执行计划之间的选择。在支持子 agent 的 harness（Claude Code、Codex）上，必须使用 subagent-driven-development。Executing-plans 保留给不支持子 agent 的 harness，并会告知用户在支持子 agent 的平台上 Superpowers 体验更佳。

**Executing-plans 不再分批**

移除了"执行 3 个任务后停下来审查"的模式。计划现在持续执行，仅在遇到阻塞时停止。

**斜杠命令已弃用**

`/brainstorm`、`/write-plan` 和 `/execute-plan` 现在显示弃用通知，引导用户使用相应的 skill。这些命令将在下一个主版本中移除。

### 新功能

**可视化 Brainstorming 伴侶**

可选的基于浏览器的伴侶，用于 brainstorming 会话。当一个主题可以从可视化中受益时，brainstorming skill 会提供在浏览器窗口中与终端会话并排显示模型、图表、对比和其他内容的选项。

- `lib/brainstorm-server/` — 包含浏览器辅助库、会话管理脚本以及深色/浅色主题框架模板的 WebSocket 服务器（"Superpowers Brainstorming"，带有 GitHub 链接）
- `skills/brainstorming/visual-companion.md` — 服务器工作流程、屏幕编写和反馈收集的分步指南
- Brainstorming skill 在其流程中增加了一个可视化伴侶决策点：在探索项目上下文后，skill 会评估即将提出的问题是否涉及视觉内容，并在自己的消息中提供伴侶
- 每个问题独立决策：即使接受了伴侶，每个问题仍会被评估是浏览器还是终端更合适
- `tests/brainstorm-server/` 中的集成测试

**文档审查系统**

使用子 agent 调度对规格和计划文档进行自动化审查循环：

- `skills/brainstorming/spec-document-reviewer-prompt.md` — 审查者检查完整性、一致性、架构和 YAGNI
- `skills/writing-plans/plan-document-reviewer-prompt.md` — 审查者检查规格对齐、任务分解、文件结构和文件大小
- Brainstorming 在编写设计文档后调度规格审查者
- Writing-plans 在每部分后包含基于块的计划审查循环
- 审查循环重复直到批准，或在 5 次迭代后升级
- `tests/claude-code/test-document-review-system.sh` 中的端到端测试
- `docs/superpowers/` 中的设计规格和实施方案

**跨 Skill 管线的架构指导**

为 brainstorming、writing-plans 和 subagent-driven-development 添加了隔离设计和文件大小感知指导：

- **Brainstorming** — 新增部分："为隔离和清晰度设计"（清晰的边界、良好定义的接口、独立可测试的单元）和"在现有代码库中工作"（遵循现有模式，仅进行有针对性的改进）
- **Writing-plans** — 新增"文件结构"部分：在定义任务之前先规划出文件和职责。新增"范围检查"后门：捕获应在 brainstorming 期间分解的多子系统规格
- **SDD 实施者** — 新增"代码组织"部分（遵循计划的文件结构，报告对文件增长的担忧）和"当您无法应对时"升级指导
- **SDD 代码质量审查者** — 现在检查架构、单元分解、计划合规性和文件增长
- **规格/计划审查者** — 架构和文件大小已添加到审查标准中
- **范围评估** — Brainstorming 现在会评估项目是否太大而无法放在一个规格中。多子系统请求会被及早标记并分解为子项目，每个子项目都有各自的规格 → 计划 → 实施周期

**Subagent-Driven Development 改进**

- **模型选择** — 按任务类型选择模型能力的指导：廉价模型用于机械化实施，标准模型用于集成，高能力模型用于架构和审查
- **实施者状态协议** — 子 agent 现在报告 DONE、DONE_WITH_CONCERNS、BLOCKED 或 NEEDS_CONTEXT。控制器会相应处理每种状态：用更多上下文重新调度、升级模型能力、分解任务或升级到人类

### 改进

**指令优先级层次**

在 using-superpowers 中添加了明确的优先级排序：

1. 用户的明确指令（CLAUDE.md、AGENTS.md、直接请求）— 最高优先级
2. Superpowers skills — 覆盖默认系统行为
3. 默认系统 prompt — 最低优先级

如果 CLAUDE.md 或 AGENTS.md 说"不要使用 TDD"而某个 skill 说"始终使用 TDD"，用户的指令优先。

**SUBAGENT-STOP 关卡**

在 using-superpowers 中添加了 `<SUBAGENT-STOP>` 块。为特定任务调度的子 agent 现在会跳过该 skill，而不是激活 1% 规则并调用完整的 skill 工作流程。

**多平台改进**

- Codex 工具映射已移至渐进披露参考文件（`references/codex-tools.md`）
- 添加了平台适配指针，以便非 Claude-Code 平台可以找到工具等价物
- 计划标题现在面向"agentic workers"而不是特指"Claude"
- 在 `docs/README.codex.md` 中记录了 Collab 功能要求

**Writing-plans 模板更新**

- 计划步骤现在使用复选框语法（`- [ ] **步骤 N:**`）进行进度跟踪
- 计划标题同时引用 subagent-driven-development 和 executing-plans，并带平台感知路由

---

## v4.3.1 (2026-02-21)

### 新增

**Cursor 支持**

Superpowers 现在可与 Cursor 的插件系统配合使用。包含一个 `.cursor-plugin/plugin.json` 清单文件和 README 中特定于 Cursor 的安装说明。SessionStart 钩子输出现在包含一个 `additional_context` 字段，与现有的 `hookSpecificOutput.additionalContext` 一同提供，以实现 Cursor 钩子兼容性。

### 修复

**Windows：恢复了用于可靠钩子执行的多语言包装器（#518, #504, #491, #487, #466, #440）**

Claude Code 在 Windows 上的 `.sh` 自动检测会在钩子命令前添加 `bash`，从而破坏执行。修复方法：

- 将 `session-start.sh` 重命名为 `session-start`（无扩展名），这样自动检测不会干扰
- 恢复了 `run-hook.cmd` 多语言包装器，具有多位置的 bash 发现功能（标准 Git for Windows 路径，然后是 PATH 回退）
- 如果未找到 bash，则静默退出，而不是报错
- 在 Unix 上，包装器通过 `exec bash` 直接运行脚本
- 使用 POSIX 安全的 `dirname "$0"` 路径解析（适用于 dash/sh，不仅限于 bash）

这修复了 Windows 上路径包含空格、缺少 WSL、MSYS 上 `set -euo pipefail` 脆弱性以及反斜杠乱码导致的 SessionStart 失败。

## v4.3.0 (2026-02-12)

此修复应显著改善 superpowers skills 的合规性，并应减少 Claude 无意中进入其原生计划模式的几率。

### 变更

**Brainstorming skill 现在强制其工作流程，而非仅描述它**

模型之前会跳过设计阶段，直接跳到实施 skill（如 frontend-design），或将整个 brainstorming 过程压缩为一个文本块。该 skill 现在使用硬关卡、强制性检查清单和 graphviz 流程来强制合规：

- `<HARD-GATE>`：在呈现设计并获得用户批准之前，不得进行实施 skill、代码或脚手架
- 必须创建为任务并按顺序完成的明确检查清单（6 项）
- 以 `writing-plans` 为唯一有效终态的 Graphviz 流程图
- 反模式提示："这太简单了，不需要设计" — 这正是模型用来跳过该过程的合理化说辞
- 设计部分的大小基于部分复杂度，而非项目复杂度

**Using-superpowers 工作流程图拦截 EnterPlanMode**

在 skill 流程图中添加了 `EnterPlanMode` 拦截。当模型即将进入 Claude 的原生计划模式时，它会检查 brainstorming 是否已发生，并路由到 brainstorming skill。计划模式永远不会被进入。

### 修复

**SessionStart 钩子现在同步运行**

将 hooks.json 中的 `async: true` 改为 `async: false`。在异步时，钩子可能在模型的第一次轮次之前未能完成，这意味着 using-superpowers 指令在第一条消息时不在上下文中。

## v4.2.0 (2026-02-05)

### 重大变更

**Codex：用原生 Skill 发现取代了 Bootstrap CLI**

`superpowers-codex` 引导 CLI、Windows `.cmd` 包装器和相关的引导内容文件已被移除。Codex 现在通过 `~/.agents/skills/superpowers/` 符号链接使用原生 skill 发现，因此旧的 `use_skill`/`find_skills` CLI 工具不再需要。

安装现在只是克隆 + 符号链接（在 INSTALL.md 中有文档记录）。不再需要 Node.js 依赖项。旧的 `~/.codex/skills/` 路径已弃用。

### 修复

**Windows：修复了 Claude Code 2.1.x 的钩子执行（#331）**

Claude Code 2.1.x 更改了钩子在 Windows 上的执行方式：它现在自动检测命令中的 `.sh` 文件并前置 `bash`。这破坏了多语言包装器模式，因为 `bash "run-hook.cmd" session-start.sh` 尝试将 `.cmd` 文件作为 bash 脚本执行。

修复：hooks.json 现在直接调用 session-start.sh。Claude Code 2.1.x 自动处理 bash 调用。还添加了 .gitattributes 以对 shell 脚本强制使用 LF 行尾（修复了 Windows 检出时的 CRLF 问题）。

**Windows：SessionStart 钩子异步运行以防止终端冻结（#404, #413, #414, #419）**

同步的 SessionStart 钩子阻止了 TUI 在 Windows 上进入原始模式，冻结了所有键盘输入。异步运行该钩子可在注入 superpowers 上下文的同时防止冻结。

**Windows：修复了 O(n^2) 的 `escape_for_json` 性能**

使用 `${input:$i:1}` 的逐字符循环在 bash 中由于子字符串复制开销是 O(n^2) 的。在 Windows Git Bash 上，这需要 60 多秒。已替换为 bash 参数替换（`${s//old/new}`），每个模式作为单次 C 级别通行运行 — 在 macOS 上快 7 倍，在 Windows 上快得多。

**Codex：修复了 Windows/PowerShell 调用（#285, #243）**

- Windows 不识别 shebang，因此直接调用无扩展名的 `superpowers-codex` 脚本会触发"打开方式"对话框。所有调用现在都以 `node` 为前缀。
- 修复了 Windows 上的 `~/` 路径扩展 — 当作为参数传递给 `node` 时，PowerShell 不会展开 `~`。已改为 `$HOME`，它在 bash 和 PowerShell 中都能正确展开。

**Codex：修复了安装程序中的路径解析**

使用 `fileURLToPath()` 而不是手动 URL 路径名解析，以在所有平台上正确处理包含空格和特殊字符的路径。

**Codex：修复了 writing-skills 中的过时 skills 路径**

已将 `~/.codex/skills/` 引用（已弃用）更新为 `~/.agents/skills/`，用于原生发现。

### 改进

**实施前现在需要 Worktree 隔离**

将 `using-git-worktrees` 添加为 `subagent-driven-development` 和 `executing-plans` 的必需 skill。实施工作流程现在明确要求在开始工作前设置隔离的 worktree，防止意外直接在 main 上工作。

**主分支保护已放宽，要求明确同意**

不再完全禁止在主分支上工作，skills 现在在获得用户明确同意的情况下允许这样做。在仍然确保用户了解影响的同时提供了更多灵活性。

**简化了安装验证**

从验证步骤中移除了 `/help` 命令检查和特定的斜杠命令列表。Skills 主要通过描述你想做什么来调用，而不是通过运行特定命令。

**Codex：在引导程序中澄清了子 Agent 工具映射**

改进了 Codex 工具如何映射到 Claude Code 等效工具以用于子 agent 工作流程的文档。

### 测试

- 添加了 subagent-driven-development 的 worktree 要求测试
- 添加了主分支红旗警告测试
- 修复了 skill 识别测试断言中的大小写敏感性

---

## v4.1.1 (2026-01-23)

### 修复

**OpenCode：根据官方文档标准化为 `plugins/` 目录（#343）**

OpenCode 的官方文档使用 `~/.config/opencode/plugins/`（复数）。我们之前的文档使用 `plugin/`（单数）。虽然 OpenCode 接受两种形式，但我们已标准化为官方约定以避免混淆。

变更：
- 在仓库结构中将 `.opencode/plugin/` 重命名为 `.opencode/plugins/`
- 更新了所有平台的所有安装文档（INSTALL.md、README.opencode.md）
- 更新了测试脚本以匹配

**OpenCode：修复了符号链接说明（#339, #342）**

- 在 `ln -s` 之前添加了明确的 `rm`（修复了重新安装时的"文件已存在"错误）
- 添加了 INSTALL.md 中缺失的 skills 符号链接步骤
- 从已弃用的 `use_skill`/`find_skills` 更新为原生的 `skill` 工具引用

---

## v4.1.0 (2026-01-23)

### 重大变更

**OpenCode：切换到原生 Skills 系统**

OpenCode 的 Superpowers 现在使用 OpenCode 原生的 `skill` 工具，而不是自定义的 `use_skill`/`find_skills` 工具。这是一个更干净的集成，可与 OpenCode 内置的 skill 发现配合使用。

**需要迁移：** Skills 必须符号链接到 `~/.config/opencode/skills/superpowers/`（请参阅更新后的安装文档）。

### 修复

**OpenCode：修复了会话启动时的 agent 重置（#226）**

之前使用 `session.prompt({ noReply: true })` 的引导注入方法导致 OpenCode 在第一条消息时将选定的 agent 重置为"build"。现在使用 `experimental.chat.system.transform` 钩子，它直接修改系统 prompt 而没有副作用。

**OpenCode：修复了 Windows 安装（#232）**

- 移除了对 `skills-core.js` 的依赖（消除了当文件被复制而非符号链接时的相对导入中断问题）
- 为 cmd.exe、PowerShell 和 Git Bash 添加了全面的 Windows 安装文档
- 记录了每个平台正确的符号链接与 junction 用法

**Claude Code：修复了 Claude Code 2.1.x 的 Windows 钩子执行**

Claude Code 2.1.x 更改了钩子在 Windows 上的执行方式：它现在自动检测命令中的 `.sh` 文件并前置 `bash`。这破坏了多语言包装器模式，因为 `bash "run-hook.cmd" session-start.sh` 尝试将 .cmd 文件作为 bash 脚本执行。

修复：hooks.json 现在直接调用 session-start.sh。Claude Code 2.1.x 自动处理 bash 调用。还添加了 .gitattributes 以对 shell 脚本强制使用 LF 行尾（修复了 Windows 检出时的 CRLF 问题）。

---

## v4.0.3 (2025-12-26)

### 改进

**加强了 using-superpowers skill 以处理明确的 Skill 请求**

解决了一个失败模式：即使用户明确按名称请求某个 skill（例如"subagent-driven-development, please"），Claude 也会跳过调用该 skill。Claude 会想"我知道那是什么意思"并直接开始工作，而不是加载 skill。

变更：
- 将"规则"从"检查是否有适用的 skill"更新为"调用相关或被请求的 skill" — 强调主动调用而非被动检查
- 添加了"在任何响应或行动之前" — 原始措辞只提到了"响应"，但 Claude 有时会在不先响应的情况下采取行动
- 添加了调用错误的 skill 也可以的 reassurance — 减少犹豫
- 添加了新的红旗："我知道那是什么意思" → 知道概念 ≠ 使用 skill

**添加了明确的 Skill 请求测试**

`tests/explicit-skill-requests/` 中的新测试套件，验证当用户按名称请求时 Claude 是否正确调用 skill。包括单轮和多轮测试场景。

## v4.0.2 (2025-12-23)

### 修复

**斜杠命令现在仅限用户使用**

为所有三个斜杠命令（`/brainstorm`、`/execute-plan`、`/write-plan`）添加了 `disable-model-invocation: true`。Claude 不能再通过 Skill 工具调用这些命令——它们仅限于用户手动调用。

底层的 skill（`superpowers:brainstorming`、`superpowers:executing-plans`、`superpowers:writing-plans`）仍然可供 Claude 自主调用。此变更防止了 Claude 调用一个只会重定向到某个 skill 的命令时产生的混淆。

## v4.0.1 (2025-12-23)

### 修复

**澄清了在 Claude Code 中访问 Skill 的方式**

修复了一个令人困惑的模式：Claude 会通过 Skill 工具调用一个 skill，然后又尝试单独读取 skill 文件。`using-superpowers` skill 现在明确指出 Skill 工具直接加载 skill 内容——无需读取文件。

- 在 `using-superpowers` 中添加了"如何访问 Skills"部分
- 将说明中的"读取 skill"改为"调用 skill"
- 更新了斜杠命令以使用完全限定的 skill 名称（例如 `superpowers:brainstorming`）

**为 receiving-code-review 添加了 GitHub 线程回复指导**（感谢 @ralphbean）

添加了关于在原始线程中回复内联审查评论的说明，而不是作为顶层 PR 评论。

**为 writing-skills 添加了自动化优于文档化的指导**（感谢 @EthanJStark）

添加了机械性约束应自动化而非文档化的指导——将 skill 留给需要判断的内容。

## v4.0.0 (2025-12-17)

### 新功能

**Subagent-Driven Development 中的两阶段代码审查**

子 agent 工作流程现在在每个任务后使用两个独立的审查阶段：

1. **规格合规审查** — 持怀疑态度的审查者验证实现是否与规格完全匹配。捕获遗漏的需求和过度构建。不信任实施者的报告——直接阅读实际代码。

2. **代码质量审查** — 仅在规格合规通过后运行。审查代码整洁性、测试覆盖率、可维护性。

这捕获了常见的失败模式：代码写得很好但不匹配要求。审查是循环而非一次性：如果审查者发现问题，实施者修复它们，然后审查者再次检查。

其他子 agent 工作流程改进：
- 控制器向工作线程提供完整任务文本（而非文件引用）
- 工作线程可以在工作前和工作期间提出澄清问题
- 报告完成前的自审清单
- 计划在开始时读取一次，提取到 TodoWrite

`skills/subagent-driven-development/` 中的新 prompt 模板：
- `implementer-prompt.md` — 包含自审清单，鼓励提问
- `spec-reviewer-prompt.md` — 对需求的持怀疑态度的验证
- `code-quality-reviewer-prompt.md` — 标准代码审查

**调试技术与工具整合**

`systematic-debugging` 现在捆绑了支持技术和工具：
- `root-cause-tracing.md` — 通过调用栈向后追溯 bug
- `defense-in-depth.md` — 在多个层添加验证
- `condition-based-waiting.md` — 用条件轮询替换任意超时
- `find-polluter.sh` — 二分查找脚本，找出哪个测试造成了污染
- `condition-based-waiting-example.ts` — 来自真实调试会话的完整实现

**测试反模式参考**

`test-driven-development` 现在包含 `testing-anti-patterns.md`，涵盖：
- 测试 mock 行为而非真实行为
- 向生产类添加仅测试使用的方法
- 在不理解依赖的情况下进行 mock
- 隐藏结构假设的不完整 mock

**Skill 测试基础设施**

三个用于验证 skill 行为的新测试框架：

`tests/skill-triggering/` — 验证 skill 是否从朴素的提示中触发，无需显式命名。测试 6 个 skill 以确保仅凭描述就足够。

`tests/claude-code/` — 使用 `claude -p` 的集成测试，用于无头测试。通过会话记录（JSONL）分析验证 skill 使用情况。包含 `analyze-token-usage.py` 用于成本跟踪。

`tests/subagent-driven-dev/` — 端到端工作流验证，包含两个完整测试项目：
- `go-fractals/` — 带有 Sierpinski/Mandelbrot 的 CLI 工具（10 个任务）
- `svelte-todo/` — 带有 localStorage 和 Playwright 的 CRUD 应用（12 个任务）

### 重大变更

**DOT 流程图作为可执行规格**

使用 DOT/GraphViz 流程图重写了关键 skill，作为权威的过程定义。散文成为辅助内容。

**描述陷阱**（在 `writing-skills` 中记录）：发现当描述包含工作流程摘要时，skill 描述会覆盖流程图内容。Claude 会跟隨简短描述而不是阅读详细的流程图。修复：描述必须是仅触发式的（"当 X 时使用"），不包含过程细节。

**Using-superpowers 中的 Skill 优先级**

当多个 skill 适用时，过程 skill（brainstorming、debugging）现在明确位于实施 skill 之前。"构建 X"首先触发 brainstorming，然后才是领域 skill。

**Brainstorming 触发条件加强**

描述改为祈使句："在任何创意工作——创建功能、构建组件、添加功能或修改行为——之前，您必须使用此 skill。"

### 重大变更

**Skill 整合** — 六个独立 skill 已合并：
- `root-cause-tracing`、`defense-in-depth`、`condition-based-waiting` → 捆绑在 `systematic-debugging/` 中
- `testing-skills-with-subagents` → 捆绑在 `writing-skills/` 中
- `testing-anti-patterns` → 捆绑在 `test-driven-development/` 中
- `sharing-skills` 已移除（已过时）

### 其他改进

- **render-graphs.js** — 从 skill 中提取 DOT 图并渲染为 SVG 的工具
- **using-superpowers 中的合理化表格** — 可扫描的格式，包含新条目："我先需要更多上下文"、"让我先探索"、"这感觉有成效"
- **docs/testing.md** — 使用 Claude Code 集成测试测试 skill 的指南

---

## v3.6.2 (2025-12-03)

### 修复

- **Linux 兼容性**：修复了多语言钩子包装器（`run-hook.cmd`）以使用 POSIX 兼容语法
  - 将第 16 行特定于 bash 的 `${BASH_SOURCE[0]:-$0}` 替换为标准 `$0`
  - 解决了 Ubuntu/Debian 系统上 `/bin/sh` 为 dash 时出现的"Bad substitution"错误
  - 修复了 #141

---

## v3.5.1 (2025-11-24)

### 变更

- **OpenCode 引导重构**：从 `chat.message` 钩子切换到 `session.created` 事件进行引导注入
  - 引导现在在会话创建时通过 `session.prompt()` 使用 `noReply: true` 注入
  - 明确告知模型 using-superpowers 已加载，以防止冗余的 skill 加载
  - 将引导内容生成整合到共享的 `getBootstrapContent()` 辅助函数中
  - 更干净的单一实现方法（移除了回退模式）

---

## v3.5.0 (2025-11-23)

### 新增

- **OpenCode 支持**：针对 OpenCode.ai 的原生 JavaScript 插件
  - 自定义工具：`use_skill` 和 `find_skills`
  - 用于在上下文压缩后保持 skill 持久性的消息插入模式
  - 通过 chat.message 钩子自动注入上下文
  - 在 session.compacted 事件上自动重新注入
  - 三级 skill 优先级：项目 > 个人 > superpowers
  - 项目本地 skills 支持（`.opencode/skills/`）
  - 用于与 Codex 代码复用的共享核心模块（`lib/skills-core.js`）
  - 具有适当隔离的自动化测试套件（`tests/opencode/`）
  - 特定平台文档（`docs/README.opencode.md`、`docs/README.codex.md`）

### 变更

- **重构了 Codex 实现**：现在使用共享的 `lib/skills-core.js` ES 模块
  - 消除了 Codex 和 OpenCode 之间的代码重复
  - skill 发现和解析的单一事实来源
  - Codex 通过 Node.js 互操作成功加载 ES 模块

- **改进了文档**：重写了 README 以清晰解释问题/解决方案
  - 移除了重复部分和冲突信息
  - 添加了完整的工作流程描述（brainstorm → plan → execute → finish）
  - 简化了平台安装说明
  - 强调 skill 检查协议而非自动激活声明

---

## v3.4.1 (2025-10-31)

### 改进

- 优化了 superpowers 引导程序，消除了冗余的 skill 执行。`using-superpowers` skill 内容现在直接在会话上下文中提供，并有清晰指导说明仅对其他 skill 使用 Skill 工具。这减少了开销，并防止了 agent 虽然已经从会话启动时获得了内容却仍手动执行 `using-superpowers` 的混淆循环。

## v3.4.0 (2025-10-30)

### 改进

- 简化了 `brainstorming` skill，回归原始的对话式愿景。移除了带有正式检查清单的重量级 6 阶段流程，转而采用自然对话：一次问一个问题，然后以 200-300 字的段落呈现设计并进行验证。保留了文档和实现交接功能。

## v3.3.1 (2025-10-28)

### 改进

- 更新了 `brainstorming` skill，要求在提问前自主进行调研，鼓励以推荐为导向的决策，并防止 agent 将优先级排序推回给人类。
- 遵循 Strunk 的"写作风格要素"原则（省略不必要的词语、将否定转为肯定形式、改进平行结构），对 `brainstorming` skill 进行了写作清晰度改进。

### Bug 修复

- 澄清了 `writing-skills` 的指导，使其指向正确的特定于 agent 的个人 skill 目录（Claude Code 为 `~/.claude/skills`，Codex 为 `~/.codex/skills`）。

## v3.3.0 (2025-10-28)

### 新功能

**实验性 Codex 支持**
- 添加了统一的 `superpowers-codex` 脚本，包含 bootstrap/use-skill/find-skills 命令
- 跨平台 Node.js 实现（可运行于 Windows、macOS、Linux）
- 命名空间的 skill：`superpowers:skill-name` 用于 superpowers skills，`skill-name` 用于个人 skill
- 当名称匹配时，个人 skill 会覆盖 superpowers skills
- 干净的 skill 显示：显示名称/描述，无原始 frontmatter
- 有用的上下文：显示每个 skill 的支持文件目录
- Codex 的工具映射：TodoWrite→update_plan、子 agent→手动回退等
- 通过最小 AGENTS.md 进行引导集成以实现自动启动
- 针对 Codex 的完整安装指南和引导说明

**与 Claude Code 集成的关键区别：**
- 单一统一脚本而不是单独的工具
- 针对 Codex 特定等价物的工具替换系统
- 简化的子 agent 处理（手动工作而非委派）
- 更新的术语："Superpowers skills"而不是"Core skills"

### 新增文件
- `.codex/INSTALL.md` — Codex 用户的安装指南
- `.codex/superpowers-bootstrap.md` — 带有 Codex 适配的引导说明
- `.codex/superpowers-codex` — 包含所有功能的统一 Node.js 可执行文件

**注意：** Codex 支持是实验性的。该集成提供核心 superpowers 功能，但可能需要根据用户反馈进行优化。

## v3.2.3 (2025-10-23)

### 改进

**将 using-superpowers skill 更新为使用 Skill 工具而非 Read 工具**
- 将 skill 调用说明从 Read 工具改为 Skill 工具
- 更新了描述："使用 Read 工具" → "使用 Skill 工具"
- 更新了步骤 3："使用 Read 工具" → "使用 Skill 工具读取并运行"
- 更新了合理化列表："读取当前版本" → "运行当前版本"

Skill 工具是在 Claude Code 中调用 skill 的正确机制。此次更新纠正了引导说明，引导 agent 使用正确的工具。

### 变更的文件
- 更新：`skills/using-superpowers/SKILL.md` — 将工具引用从 Read 改为 Skill

## v3.2.2 (2025-10-21)

### 改进

**加强了 using-superpowers skill 以对抗 agent 的合理化规避**
- 添加了极其重要的块，使用绝对语言说明强制性 skill 检查
  - "即使只有 1% 的可能性适用某个 skill，您也必须阅读它"
  - "您没有选择。您不能通过合理化来逃脱。"
- 添加了强制性的首次响应协议检查清单
  - agent 在任何响应前必须完成的 5 步流程
  - 明确的"未完成此步骤的响应 = 失败"后果
- 添加了常见合理化部分，包含 8 种特定的规避模式
  - "这只是个简单问题" → 错误
  - "我可以快速检查文件" → 错误
  - "让我先收集信息" → 错误
  - 以及另外 5 种在 agent 行为中观察到的常见模式

这些变更解决了观察到的 agent 行为：尽管有明确的指令，它们仍会围绕 skill 使用进行合理化。强硬的措辞和预先的反驳旨在使不合规变得更困难。

### 变更的文件
- 更新：`skills/using-superpowers/SKILL.md` — 添加了三层强制措施以防止跳过 skill 的合理化

## v3.2.1 (2025-10-20)

### 新功能

**代码审查者 agent 现已包含在插件中**
- 将 `superpowers:code-reviewer` agent 添加到插件的 `agents/` 目录
- Agent 提供针对计划和编码标准的系统化代码审查
- 以前需要用户拥有个人 agent 配置
- 所有 skill 引用已更新为使用带命名空间的 `superpowers:code-reviewer`
- 修复了 #55

### 变更的文件
- 新增：`agents/code-reviewer.md` — 带有审查清单和输出格式的 agent 定义
- 更新：`skills/requesting-code-review/SKILL.md` — 引用 `superpowers:code-reviewer`
- 更新：`skills/subagent-driven-development/SKILL.md` — 引用 `superpowers:code-reviewer`

## v3.2.0 (2025-10-18)

### 新功能

**Brainstorming 工作流程中的设计文档**
- 向 brainstorming skill 添加了阶段 4：设计文档
- 设计文档现在在实施前写入 `docs/plans/YYYY-MM-DD-<topic>-design.md`
- 恢复了在技能转换期间丢失的原始 brainstorming 命令的功能
- 文档在 worktree 设置和实施规划之前编写
- 使用子 agent 进行了测试，以验证在时间压力下的合规性

### 重大变更

**Skill 引用命名空间标准化**
- 所有内部 skill 引用现在使用 `superpowers:` 命名空间前缀
- 更新格式：`superpowers:test-driven-development`（之前仅为 `test-driven-development`）
- 影响所有 REQUIRED SUB-SKILL、RECOMMENDED SUB-SKILL 和 REQUIRED BACKGROUND 引用
- 与使用 Skill 工具调用 skill 的方式保持一致
- 更新的文件：brainstorming、executing-plans、subagent-driven-development、systematic-debugging、testing-skills-with-subagents、writing-plans、writing-skills

### 改进

**设计与实施计划的命名**
- 设计文档使用 `-design.md` 后缀以防止文件名冲突
- 实施计划继续使用现有的 `YYYY-MM-DD-<feature-name>.md` 格式
- 两者都存储在 `docs/plans/` 目录中，命名区分清晰

## v3.1.1 (2025-10-17)

### Bug 修复

- **修复了 README 中的命令语法**（#44）— 更新了所有命令引用以使用正确的命名空间语法（`/superpowers:brainstorm` 而非 `/brainstorm`）。插件提供的命令由 Claude Code 自动添加命名空间以避免插件之间的冲突。

## v3.1.0 (2025-10-17)

### 重大变更

**Skill 名称标准化为小写**
- 所有 skill frontmatter 的 `name:` 字段现在使用与目录名称匹配的小写 kebab-case
- 示例：`brainstorming`、`test-driven-development`、`using-git-worktrees`
- 所有 skill 声明和交叉引用已更新为小写格式
- 这确保了目录名称、frontmatter 和文档之间的命名一致性

### 新功能

**增强的 Brainstorming skill**
- 添加了快速参考表，显示阶段、活动和工具使用
- 添加了可复制的进度跟踪工作流程检查清单
- 添加了何时重新审视早期阶段的决策流程图
- 添加了全面的 AskUserQuestion 工具指导及具体示例
- 添加了"提问模式"部分，解释何时使用结构化问题与开放性问题
- 将关键原则重组为可扫描的表格

**Anthropic 最佳实践集成**
- 添加了 `skills/writing-skills/anthropic-best-practices.md` — 官方 Anthropic skill 编写指南
- 在 writing-skills SKILL.md 中引用以提供全面指导
- 提供渐进披露、工作流程和评估的模式

### 改进

**Skill 交叉引用清晰度**
- 所有 skill 引用现在使用明确的必需性标记：
  - `**REQUIRED BACKGROUND:**` — 必须了解的 prerequisites
  - `**REQUIRED SUB-SKILL:**` — 工作流程中必须使用的 skill
  - `**Complementary skills:**` — 可选但有帮助的相关 skill
- 移除了旧的路径格式（`skills/collaboration/X` → 仅 `X`）
- 使用分类关系（必需与互补）更新了集成部分
- 使用最佳实践更新了交叉引用文档

**与 Anthropic 最佳实践的对齐**
- 修复了描述语法和语态（完全第三人称）
- 添加了用于扫描的快速参考表
- 添加了 Claude 可以复制和跟踪的工作流程检查清单
- 适当地使用流程图处理非显而易见的决策点
- 改进了可扫描的表格格式
- 所有 skill 远低于 500 行的建议

### Bug 修复

- **重新添加了缺失的命令重定向** — 恢复了在 v3.0 迁移中意外移除的 `commands/brainstorm.md` 和 `commands/write-plan.md`
- 修复了 `defense-in-depth` 名称不匹配（原为 `Defense-in-Depth-Validation`）
- 修复了 `receiving-code-review` 名称不匹配（原为 `Code-Review-Reception`）
- 修复了 `commands/brainstorm.md` 中引用的正确 skill 名称
- 移除了对不存在的相关 skill 的引用

### 文档

**Writing-skills 改进**
- 使用明确的必需性标记更新了交叉引用指导
- 添加了对 Anthropic 官方最佳实践的引用
- 改进了展示正确 skill 引用格式的示例

## v3.0.1 (2025-10-16)

### 变更

我们现在使用 Anthropic 官方的 skills 系统！

## v2.0.2 (2025-10-12)

### Bug 修复

- **修复了本地 skills 仓库领先于上游时的错误警告** — 初始化脚本在本地仓库的提交领先于上游时错误地警告"上游有新的技能可用"。逻辑现在正确区分三种 git 状态：本地落后（应该更新）、本地领先（无警告）和分叉（应该警告）。

## v2.0.1 (2025-10-12)

### Bug 修复

- **修复了插件上下文中的 session-start 钩子执行**（#8, PR #9）— 钩子静默失败并显示"插件钩子错误"，导致 skills 上下文无法加载。已修复：
  - 在 Claude Code 的执行上下文中 BASH_SOURCE 未绑定时，使用 `${BASH_SOURCE[0]:-$0}` 回退
  - 在过滤状态标志时添加 `|| true` 以优雅地处理空 grep 结果

---

# Superpowers v2.0.0 发行说明

## 概述

Superpowers v2.0 通过一次重大的架构转变，使技能更加易用、可维护和社区驱动。

首要的变化是 **skills 仓库分离**：所有技能、脚本和文档已从插件迁移到一个专门的仓库（[obra/superpowers-skills](https://github.com/obra/superpowers-skills)）。这将 superpowers 从一个单体插件转变为一个轻量级的 shim，负责管理 skills 仓库的本地克隆。技能在会话启动时自动更新。用户可以通过标准的 git 工作流程进行 fork 和贡献改进。技能库独立于插件进行版本管理。

除了基础设施，此版本还增加了九个专注于问题解决、研究和架构的新技能。我们使用祈使语气和更清晰的结构重写了核心的 **using-skills** 文档，使 Claude 更容易理解何时以及如何使用技能。**find-skills** 现在输出可以直接粘贴到 Read 工具中的路径，消除了技能发现工作流程中的摩擦。

用户体验无缝操作：插件自动处理克隆、fork 和更新。贡献者发现新的架构使改进和分享技能变得轻而易举。此版本为技能作为社区资源快速发展奠定了基础。

## 重大变更

### Skills 仓库分离

**最大的变化：** 技能不再存在于插件中。它们已被移到一个单独的仓库 [obra/superpowers-skills](https://github.com/obra/superpowers-skills)。

**这对您意味着什么：**

- **首次安装：** 插件自动将技能克隆到 `~/.config/superpowers/skills/`
- **Fork：** 在设置过程中，您将获得 fork 技能仓库的选项（如果安装了 `gh`）
- **更新：** 技能在会话启动时自动更新（尽可能使用快进）
- **贡献：** 在分支上工作，本地提交，向上游提交 PR
- **不再有遮蔽：** 旧的两层系统（个人/核心）已替换为单一仓库分支工作流程

**迁移：**

如果您有现有安装：
1. 您旧的 `~/.config/superpowers/.git` 将备份到 `~/.config/superpowers/.git.bak`
2. 旧技能将备份到 `~/.config/superpowers/skills.bak`
3. 将在 `~/.config/superpowers/skills/` 创建 obra/superpowers-skills 的新克隆

### 已移除的功能

- **个人 superpowers 覆盖系统** — 已替换为 git 分支工作流程
- **setup-personal-superpowers 钩子** — 已由 initialize-skills.sh 替代

## 新功能

### Skills 仓库基础设施

**自动克隆与设置**（`lib/initialize-skills.sh`）
- 首次运行时克隆 obra/superpowers-skills
- 如果安装了 GitHub CLI，则提供创建 fork 的选项
- 正确设置 upstream/origin 远程仓库
- 处理从旧安装的迁移

**自动更新**
- 每次会话启动时从跟踪远程仓库获取
- 尽可能使用快进自动合并
- 在需要手动同步时通知（分支分叉）
- 使用 pulling-updates-from-skills-repository skill 进行手动同步

### 新 Skills

**问题解决 Skills**（`skills/problem-solving/`）
- **collision-zone-thinking** — 强制组合不相关的概念以产生突发洞见
- **inversion-exercise** — 翻转假设以揭示隐藏的约束
- **meta-pattern-recognition** — 跨领域发现通用原则
- **scale-game** — 在极端条件下测试以揭示基本真理
- **simplification-cascades** — 找到能消除多个组件的见解
- **when-stuck** — 分派到正确的问题解决技术

**研究 Skills**（`skills/research/`）
- **tracing-knowledge-lineages** — 理解思想如何随时间演变

**架构 Skills**（`skills/architecture/`）
- **preserving-productive-tensions** — 保留多个有效方法，而不是强制过早解决

### Skills 改进

**using-skills（原名 getting-started）**
- 从 getting-started 重命名为 using-skills
- 使用祈使语气完全重写（v4.0.0）
- 将关键规则前置
- 为所有工作流程添加了"为什么"解释
- 引用中始终包含 /SKILL.md 后缀
- 更清晰的刚性规则与灵活模式之间的区别

**writing-skills**
- 交叉引用指导从 using-skills 移出
- 添加了 token 效率部分（字数目标）
- 改进了 CSO（Claude 搜索优化）指导

**sharing-skills**
- 更新以适应新的分支和 PR 工作流程（v2.0.0）
- 移除了个人/核心分离的引用

**pulling-updates-from-skills-repository**（新增）
- 与上游同步的完整工作流程
- 取代旧的"updating-skills"技能

### 工具改进

**find-skills**
- 现在输出带有 /SKILL.md 后缀的完整路径
- 使路径可直接用于 Read 工具
- 更新了帮助文本

**skill-run**
- 从 scripts/ 移至 skills/using-skills/
- 改进了文档

### 插件基础设施

**会话启动钩子**
- 现在从技能仓库位置加载
- 在会话启动时显示完整技能列表
- 打印技能位置信息
- 显示更新状态（更新成功 / 落后于上游）
- 将"技能落后"警告移至输出末尾

**环境变量**
- `SUPERPOWERS_SKILLS_ROOT` 设置为 `~/.config/superpowers/skills`
- 在所有路径中一致使用

## Bug 修复

- 修复了 fork 时重复添加上游远程仓库的问题
- 修复了 find-skills 输出中双重"skills/"前缀的问题
- 从 session-start 移除了过时的 setup-personal-superpowers 调用
- 修复了钩子和命令中的路径引用

## 文档

### README
- 针对新的技能仓库架构进行了更新
- 突出的 superpowers-skills 仓库链接
- 更新了自动更新描述
- 修复了技能名称和引用
- 更新了 Meta 技能列表

### 测试文档
- 添加了全面的测试检查清单（`docs/TESTING-CHECKLIST.md`）
- 创建了用于测试的本地市场配置
- 记录了手动测试场景

## 技术细节

### 文件变更

**新增：**
- `lib/initialize-skills.sh` — 技能仓库初始化和自动更新
- `docs/TESTING-CHECKLIST.md` — 手动测试场景
- `.claude-plugin/marketplace.json` — 本地测试配置

**移除：**
- `skills/` 目录（82 个文件）— 现在位于 obra/superpowers-skills
- `scripts/` 目录 — 现在位于 obra/superpowers-skills/skills/using-skills/
- `hooks/setup-personal-superpowers.sh` — 已过时

**修改：**
- `hooks/session-start.sh` — 使用来自 ~/.config/superpowers/skills 的技能
- `commands/brainstorm.md` — 更新路径为 SUPERPOWERS_SKILLS_ROOT
- `commands/write-plan.md` — 更新路径为 SUPERPOWERS_SKILLS_ROOT
- `commands/execute-plan.md` — 更新路径为 SUPERPOWERS_SKILLS_ROOT
- `README.md` — 为新架构完全重写

### 提交历史

此版本包括：
- 20+ 个用于技能仓库分离的提交
- PR #1：受 Amplifier 启发的问题解决和研究技能
- PR #2：个人 superpowers 覆盖系统（后被替换）
- 多个技能优化和文档改进

## 升级说明

### 全新安装

```bash
# 在 Claude Code 中
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace
```

插件会自动处理一切。

### 从 v1.x 升级

1. **备份您的个人技能**（如果有）：
   ```bash
   cp -r ~/.config/superpowers/skills ~/superpowers-skills-backup
   ```

2. **更新插件：**
   ```bash
   /plugin update superpowers
   ```

3. **下次会话启动时：**
   - 旧安装将自动备份
   - 将克隆新的技能仓库
   - 如果您有 GitHub CLI，将提供 fork 选项

4. **迁移个人技能**（如果有）：
   - 在本地技能仓库中创建一个分支
   - 从备份中复制您的个人技能
   - 提交并推送到您的 fork
   - 考虑通过 PR 贡献回来

## 下一步规划

### 对于用户

- 探索新的问题解决技能
- 尝试基于分支的技能改进工作流程
- 向社区贡献技能

### 对于贡献者

- 技能仓库现在位于 https://github.com/obra/superpowers-skills
- Fork → 分支 → PR 工作流程
- 查看 skills/meta/writing-skills/SKILL.md 了解文档的 TDD 方法

## 已知问题

目前没有已知问题。

## 致谢

- 问题解决技能灵感来自 Amplifier 模式
- 社区贡献和反馈
- 对技能有效性进行了广泛的测试和迭代

---

**完整更新日志：** https://github.com/obra/superpowers/compare/dd013f6...main
**技能仓库：** https://github.com/obra/superpowers-skills
**问题反馈：** https://github.com/obra/superpowers/issues
