# Superpowers for OpenCode

Complete guide for using Superpowers with [OpenCode.ai](https://opencode.ai).

## Installation

将 superpowers 添加到 `opencode.json`（全局或项目级别）的 `plugin` 数组中：

```json
{
  "plugin": ["superpowers@git+https://github.com/obra/superpowers.git"]
}
```

重新启动 OpenCode。插件通过 OpenCode 的插件管理器安装并注册所有 skills。

通过提问验证："Tell me about your superpowers"

OpenCode 使用自己的插件安装方式。如果你同时使用 Claude Code、Codex 或其他 harness，请为每个环境单独安装 Superpowers。

### Migrating from the old symlink-based install

如果你之前使用 `git clone` 和 symlink 方式安装过 superpowers，请移除旧的配置：

```bash
# Remove old symlinks
rm -f ~/.config/opencode/plugins/superpowers.js
rm -rf ~/.config/opencode/skills/superpowers

# Optionally remove the cloned repo
rm -rf ~/.config/opencode/superpowers

# Remove skills.paths from opencode.json if you added one for superpowers
```

然后按照上述安装步骤操作。

## Usage

### Finding Skills

使用 OpenCode 原生的 `skill` 工具列出所有可用的 skills：

```
use skill tool to list skills
```

### Loading a Skill

```
use skill tool to load superpowers/brainstorming
```

### Personal Skills

在 `~/.config/opencode/skills/` 中创建自己的 skills：

```bash
mkdir -p ~/.config/opencode/skills/my-skill
```

创建 `~/.config/opencode/skills/my-skill/SKILL.md`：

```markdown
---
name: my-skill
description: Use when [condition] - [what it does]
---

# My Skill

[Your skill content here]
```

### Project Skills

在项目内的 `.opencode/skills/` 中创建项目特定的 skills。

**Skill 优先级：** 项目 skills > 个人 skills > Superpowers skills

## Updating

OpenCode 通过 git 后端的包规范安装 Superpowers。某些 OpenCode 和 Bun 版本会在锁文件或缓存中固定该解析后的 git 依赖，因此重启可能不会获取最新的 Superpowers 提交。如果更新未生效，请清除 OpenCode 的包缓存或重新安装插件。

要固定特定版本，请使用分支或标签：

```json
{
  "plugin": ["superpowers@git+https://github.com/obra/superpowers.git#v5.0.3"]
}
```

## How It Works

该插件做两件事：

1. **注入 bootstrap 上下文**：通过 `experimental.chat.system.transform` hook，为每次对话添加 superpowers 感知能力。
2. **注册 skills 目录**：通过 `config` hook，使 OpenCode 无需 symlink 或手动配置即可发现所有 superpowers skills。

### Tool Mapping

为 Claude Code 编写的 skills 会自动适配到 OpenCode：

- `TodoWrite` → `todowrite`
- `Task` with subagents → OpenCode 的 `@mention` 系统
- `Skill` tool → OpenCode 原生的 `skill` 工具
- 文件操作 → OpenCode 原生工具

## Troubleshooting

### Plugin not loading

1. 检查 OpenCode 日志：`opencode run --print-logs "hello" 2>&1 | grep -i superpowers`
2. 验证 `opencode.json` 中的 plugin 行是否正确
3. 确保你运行的是最新版本的 OpenCode

### Windows install issues

某些 Windows 版 OpenCode 的构建存在与 git 后端包规范相关的安装问题，包括 `git+https` URL 的缓存路径以及 Bun 即使在正常终端中可运行也无法找到 `git.exe` 的情况。如果 OpenCode 无法安装插件，请尝试使用系统 npm 安装并将 OpenCode 指向本地包：

```powershell
npm install superpowers@git+https://github.com/obra/superpowers.git --prefix "$HOME\.config\opencode"
```

然后在 `opencode.json` 中使用已安装的包路径：

```json
{
  "plugin": ["~/.config/opencode/node_modules/superpowers"]
}
```

### Skills not found

1. 使用 OpenCode 的 `skill` 工具列出可用的 skills
2. 检查插件是否正在加载（参见上文）
3. 每个 skill 需要一个包含有效 YAML frontmatter 的 `SKILL.md` 文件

### Bootstrap not appearing

1. 检查 OpenCode 版本是否支持 `experimental.chat.system.transform` hook
2. 更改配置后重启 OpenCode

## Getting Help

- 报告问题：https://github.com/obra/superpowers/issues
- 主要文档：https://github.com/obra/superpowers
- OpenCode 文档：https://opencode.ai/docs/
