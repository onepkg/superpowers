# Gemini CLI 工具映射

Skill 使用 Claude Code 的工具名称。当你在 skill 中遇到这些名称时，请使用你所在平台的等价工具：

| Skill 中引用的工具 | Gemini CLI 的等价工具 |
|-----------------|----------------------|
| `Read` (文件读取) | `read_file` |
| `Write` (文件创建) | `write_file` |
| `Edit` (文件编辑) | `replace` |
| `Bash` (运行命令) | `run_shell_command` |
| `Grep` (搜索文件内容) | `grep_search` |
| `Glob` (按名称搜索文件) | `glob` |
| `TodoWrite` (任务追踪) | `write_todos` |
| `Skill` 工具 (调用 skill) | `activate_skill` |
| `WebSearch` | `google_web_search` |
| `WebFetch` | `web_fetch` |
| `Task` 工具 (派发子代理) | `@agent-name` (参见 [子代理支持](#subagent-support)) |

## 子代理支持

Gemini CLI 通过 `@` 语法原生支持子代理。使用内置的 `@generalist` 代理来派发任何任务——它拥有所有工具的使用权限，并会遵循你提供的提示。

当 skill 指示派发一个指定名称的代理类型时，请使用 `@generalist` 并附上 skill 提示模板中的完整提示内容：

| Skill 指令 | Gemini CLI 的等价操作 |
|-------------------|----------------------|
| `Task tool (superpowers:implementer)` | 使用已填充的 `implementer-prompt.md` 模板调用 `@generalist` |
| `Task tool (superpowers:spec-reviewer)` | 使用已填充的 `spec-reviewer-prompt.md` 模板调用 `@generalist` |
| `Task tool (superpowers:code-reviewer)` | `@code-reviewer` (内置代理) 或使用已填充的审查提示调用 `@generalist` |
| `Task tool (superpowers:code-quality-reviewer)` | 使用已填充的 `code-quality-reviewer-prompt.md` 模板调用 `@generalist` |
| `Task tool (general-purpose)` 带内联提示 | 使用你的内联提示调用 `@generalist` |

### 提示内容填充

Skill 提供的提示模板中包含 `{WHAT_WAS_IMPLEMENTED}` 或 `[FULL TEXT of task]` 等占位符。填充所有占位符，并将完整的提示作为消息传递给 `@generalist`。提示模板本身包含代理的角色、审查标准和预期输出格式——`@generalist` 会遵循它。

### 并行派发

Gemini CLI 支持并行子代理派发。当 skill 要求你并行派发多个独立的子代理任务时，请在同一个提示中同时请求所有这些 `@generalist` 或指定名称的子代理任务。保持有依赖关系的任务顺序执行，但不要仅仅为了保持历史记录简洁而将独立的子代理任务串行化。

## 额外的 Gemini CLI 工具

以下工具在 Gemini CLI 中可用，但在 Claude Code 中没有对应的等价工具：

| 工具 | 用途 |
|------|---------|
| `list_directory` | 列出文件和子目录 |
| `save_memory` | 将事实信息持久化到跨会话的 GEMINI.md 中 |
| `ask_user` | 向用户请求结构化输入 |
| `tracker_create_task` | 丰富的事务管理（创建、更新、列出、可视化） |
| `enter_plan_mode` / `exit_plan_mode` | 在进行更改前切换到只读研究模式 |
