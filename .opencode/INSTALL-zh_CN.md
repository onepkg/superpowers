# 为 OpenCode 安装 Superpowers

## 前提条件

- 已安装 [OpenCode.ai](https://opencode.ai)

## 安装

将 superpowers 添加到你的 `opencode.json`（全局或项目级别）的 `plugin` 数组中：

```json
{
  "plugin": ["superpowers@git+https://github.com/obra/superpowers.git"]
}
```

重启 OpenCode。该插件会通过 OpenCode 的插件管理器安装并注册所有 skills。

通过询问以下内容来验证："Tell me about your superpowers"

OpenCode 使用自己的插件安装方式。如果你也使用 Claude Code、Codex 或其他 harness，请为每个环境分别安装 Superpowers。

## 从旧的基于符号链接的安装迁移

如果你之前使用 `git clone` 和符号链接安装了 superpowers，请移除旧的配置：

```bash
# Remove old symlinks
rm -f ~/.config/opencode/plugins/superpowers.js
rm -rf ~/.config/opencode/skills/superpowers

# Optionally remove the cloned repo
rm -rf ~/.config/opencode/superpowers

# Remove skills.paths from opencode.json if you added one for superpowers
```

然后按照上面的安装步骤操作。

## 使用方法

使用 OpenCode 原生的 `skill` 工具：

```
use skill tool to list skills
use skill tool to load superpowers/brainstorming
```

## 更新

OpenCode 通过基于 git 的包规范安装 Superpowers。某些 OpenCode 和 Bun 版本会在锁文件或缓存中固定已解析的 git 依赖，因此重启后可能不会获取最新的 Superpowers 提交。如果更新未生效，请清除 OpenCode 的包缓存或重新安装插件。

要固定特定版本：

```json
{
  "plugin": ["superpowers@git+https://github.com/obra/superpowers.git#v5.0.3"]
}
```

## 故障排除

### 插件未加载

1. 检查日志：`opencode run --print-logs "hello" 2>&1 | grep -i superpowers`
2. 验证你的 `opencode.json` 中的插件行
3. 确保你运行的是最新版本的 OpenCode

### Windows 安装问题

某些 Windows 版本的 OpenCode 在 git 支持的插件规范方面存在上游安装程序问题，包括 `git+https` URL 的缓存路径，以及即使在正常终端中可以工作，Bun 也无法找到 `git.exe`。如果 OpenCode 无法安装该插件，请尝试使用系统 npm 安装，并将 OpenCode 指向本地包：

```powershell
npm install superpowers@git+https://github.com/obra/superpowers.git --prefix "$HOME\.config\opencode"
```

然后在 `opencode.json` 中使用已安装的包路径：

```json
{
  "plugin": ["~/.config/opencode/node_modules/superpowers"]
}
```

### 未找到 Skills

1. 使用 `skill` 工具列出已发现的内容
2. 检查插件是否正在加载（见上文）

### 工具映射

当 skills 引用 Claude Code 工具时：
- `TodoWrite` → `todowrite`
- 带子代理的 `Task` → `@mention` 语法
- `Skill` 工具 → OpenCode 原生的 `skill` 工具
- 文件操作 → 你的原生工具

## 获取帮助

- 报告问题：https://github.com/obra/superpowers/issues
- 完整文档：https://github.com/obra/superpowers/blob/main/docs/README.opencode.md
