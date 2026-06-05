# Codex 工具映射

Skills 使用 Claude Code 的工具名。当你在 skill 中遇到这些工具时，请使用你平台的对应工具：

| Skill 中引用的工具 | Codex 对应工具 |
|-----------------|------------------|
| `Task` 工具（派生子 agent） | `spawn_agent`（参见[派生子 agent 需要多 agent 支持](#subagent-dispatch-requires-multi-agent-support)） |
| 多个 `Task` 调用（并行） | 多个 `spawn_agent` 调用 |
| Task 返回结果 | `wait_agent` |
| Task 自动完成 | `close_agent` 释放槽位 |
| `TodoWrite`（任务跟踪） | `update_plan` |
| `Skill` 工具（调用 skill） | Skills 原生加载——只需遵循指令 |
| `Read`、`Write`、`Edit`（文件操作） | 使用你平台的原生文件工具 |
| `Bash`（运行命令） | 使用你平台的原生 Shell 工具 |

## 派生子 agent 需要多 agent 支持

添加到你的 Codex 配置（`~/.codex/config.toml`）：

```toml
[features]
multi_agent = true
```

这为 `dispatching-parallel-agents` 和 `subagent-driven-development` 等 skills 启用了 `spawn_agent`、`wait_agent` 和 `close_agent`。

遗留说明：`rust-v0.115.0` 之前的 Codex 构建版本将已生成 agent 的等待暴露为 `wait`。当前 Codex 对已生成的 agent 使用 `wait_agent`。`wait` 名称现在属于 code-mode 的 `exec/wait`，它通过 `cell_id` 恢复已暂停的 exec 单元；它不是已生成 agent 的结果工具。

## 环境检测

创建 worktree 或结束分支的 Skills 应首先使用只读 git 命令检测其环境：

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
```

- `GIT_DIR != GIT_COMMON` → 已在链接的 worktree 中（跳过创建）
- `BRANCH` 为空 → 分离 HEAD（无法从沙箱创建分支/推送/提交 PR）

请参阅 `using-git-worktrees` 的第 0 步和 `finishing-a-development-branch` 的第 1 步，了解每个 skill 如何使用这些信号。

## Codex App 完成处理

当沙箱阻止分支/推送操作（在外部管理的 worktree 中处于分离 HEAD 状态）时，agent 会提交所有工作并通知用户使用 App 的原生控件：

- **"Create branch"** — 命名分支，然后通过 App UI 提交/推送/创建 PR
- **"Hand off to local"** — 将工作移交给用户的本地仓库

Agent 仍然可以运行测试、暂存文件，并输出建议的分支名、提交信息和 PR 描述供用户复制。
