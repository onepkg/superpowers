# Superpowers

Superpowers 是一套完整的软件开发方法论，专为你的编码代理打造，构建于一组可组合的 Skills 以及一些确保代理使用它们的初始指令之上。

## 快速开始

为你的代理赋予 Superpowers：[Claude Code](#claude-code)，[Codex CLI](#codex-cli)，[Codex App](#codex-app)，[Factory Droid](#factory-droid)，[Gemini CLI](#gemini-cli)，[OpenCode](#opencode)，[Cursor](#cursor)，[GitHub Copilot CLI](#github-copilot-cli)。

## 工作原理

从你启动编码代理的那一刻开始。当它发现你在构建某个东西时，它*不会*直接跳入编码。相反，它会退一步，询问你真正想要做什么。

一旦从对话中梳理出规格说明，它会以足够短小、便于阅读和消化的片段展示给你。

在你确认设计之后，你的代理会制定一份实施计划——这份计划清晰到即使是一个热情但品味欠佳、缺乏判断力、没有项目背景且厌恶测试的初级工程师也能照着执行。它强调真正的红/绿 TDD、YAGNI（You Aren't Gonna Need It）和 DRY。

接下来，一旦你说"开始"，它会启动一个*子代理驱动开发*流程，让代理逐个处理每个工程任务，检查并评审它们的工作，然后继续推进。Claude 通常能够自主工作几个小时而不会偏离你共同制定的计划。

还有很多其他内容，但以上是该系统的核心。而且由于 Skills 会自动触发，你不需要做任何特殊操作。你的编码代理直接拥有了 Superpowers。


## 赞助

如果 Superpowers 帮助你做了能赚钱的事情，并且你愿意的话，我将非常感激你能考虑[赞助我的开源工作](https://github.com/sponsors/obra)。

谢谢！

- Jesse


## 安装

安装方式因 harness 而异。如果你使用多个 harness，请为每个 harness 单独安装 Superpowers。

### Claude Code

Superpowers 可通过[官方 Claude 插件市场](https://claude.com/plugins/superpowers)获取。

#### 官方市场

- 从 Anthropic 的官方市场安装插件：

  ```bash
  /plugin install superpowers@claude-plugins-official
  ```

#### Superpowers 市场

Superpowers 市场提供 Superpowers 及其他一些 Claude Code 相关插件。

- 注册市场：

  ```bash
  /plugin marketplace add obra/superpowers-marketplace
  ```

- 从该市场安装插件：

  ```bash
  /plugin install superpowers@superpowers-marketplace
  ```

### Codex CLI

Superpowers 可通过[官方 Codex 插件市场](https://github.com/openai/plugins)获取。

- 打开插件搜索界面：

  ```bash
  /plugins
  ```

- 搜索 Superpowers：

  ```bash
  superpowers
  ```

- 选择 `Install Plugin`。

### Codex App

Superpowers 可通过[官方 Codex 插件市场](https://github.com/openai/plugins)获取。

- 在 Codex 应用中，点击侧边栏中的 Plugins。
- 你应该会在 Coding 部分看到 `Superpowers`。
- 点击 Superpowers 旁边的 `+` 并按照提示操作。

### Factory Droid

- 注册市场：

  ```bash
  droid plugin marketplace add https://github.com/obra/superpowers
  ```

- 安装插件：

  ```bash
  droid plugin install superpowers@superpowers
  ```

### Gemini CLI

- 安装扩展：

  ```bash
  gemini extensions install https://github.com/obra/superpowers
  ```

- 稍后更新：

  ```bash
  gemini extensions update superpowers
  ```

### OpenCode

OpenCode 使用自己的插件安装方式；即使你已经在其他 harness 中使用 Superpowers，也需要单独安装。

- 告诉 OpenCode：

  ```
  Fetch and follow instructions from https://raw.githubusercontent.com/obra/superpowers/refs/heads/main/.opencode/INSTALL.md
  ```

- 详细文档：[docs/README.opencode.md](docs/README.opencode.md)

### Cursor

- 在 Cursor Agent 聊天中，从市场安装：

  ```text
  /add-plugin superpowers
  ```

- 或者在插件市场中搜索 "superpowers"。

### GitHub Copilot CLI

- 注册市场：

  ```bash
  copilot plugin marketplace add obra/superpowers-marketplace
  ```

- 安装插件：

  ```bash
  copilot plugin install superpowers@superpowers-marketplace
  ```

## 基本工作流

1. **brainstorming** - 在编写代码之前激活。通过提问来打磨粗略想法，探索替代方案，分块呈现设计以供验证。保存设计文档。

2. **using-git-worktrees** - 设计批准后激活。创建隔离的工作空间（新分支），运行项目设置，验证干净的测试基线。

3. **writing-plans** - 在设计获批后激活。将工作分解为小任务（每个 2-5 分钟）。每个任务都有精确的文件路径、完整代码和验证步骤。

4. **subagent-driven-development** 或 **executing-plans** - 有计划时激活。为每个任务分派全新的子代理，进行两阶段评审（先规范合规性，再代码质量），或以批次执行并加入人工检查点。

5. **test-driven-development** - 实施期间激活。强制 RED-GREEN-REFACTOR：编写失败测试，观察它失败，编写最简代码，观察它通过，提交。删除测试之前编写的代码。

6. **requesting-code-review** - 任务之间激活。对照计划进行评审，按严重程度报告问题。关键问题会阻止进度。

7. **finishing-a-development-branch** - 任务完成时激活。验证测试，呈现选项（合并/PR/保留/丢弃），清理 worktree。

**代理在任何任务之前都会检查相关的 Skills。这是强制性的工作流，而非建议。**

## 内部包含

### Skills 库

**测试**
- **test-driven-development** - RED-GREEN-REFACTOR 循环（包含测试反模式参考）

**调试**
- **systematic-debugging** - 4 阶段根因定位流程（包含根因追踪、纵深防御、基于条件的等待技术）
- **verification-before-completion** - 确保问题真正修复

**协作**
- **brainstorming** - 苏格拉底式设计打磨
- **writing-plans** - 详细的实施计划
- **executing-plans** - 带检查点的批次执行
- **dispatching-parallel-agents** - 并发子代理工作流
- **requesting-code-review** - 预评审检查清单
- **receiving-code-review** - 回应反馈
- **using-git-worktrees** - 并行开发分支
- **finishing-a-development-branch** - 合并/PR 决策工作流
- **subagent-driven-development** - 快速迭代，带两阶段评审（先规范合规性，再代码质量）

**元**
- **writing-skills** - 遵循最佳实践创建新 Skills（包含测试方法论）
- **using-superpowers** - Skills 系统介绍

## 理念

- **测试驱动开发** - 始终先写测试
- **系统性优于临时性** - 流程优于猜测
- **降低复杂性** - 以简洁为首要目标
- **证据优于断言** - 在宣布成功之前先验证

阅读[原始发布公告](https://blog.fsck.com/2025/10/09/superpowers/)。

## 贡献

以下是 Superpowers 的一般贡献流程。请记住，我们通常不接受新 Skills 的贡献，并且对 Skills 的任何更新都必须在我们支持的所有编码代理上正常工作。

1. Fork 仓库
2. 切换到 'dev' 分支
3. 为你的工作创建一个分支
4. 遵循 `writing-skills` skill 来创建和测试新的或修改过的 Skills
5. 提交 PR，务必填写 PR 模板。

完整指南请参见 `skills/writing-skills/SKILL.md`。

## 更新

Superpowers 的更新方式在一定程度上取决于编码代理，但通常是自动的。

## 许可证

MIT 许可证 - 详见 LICENSE 文件

## 社区

Superpowers 由 [Jesse Vincent](https://blog.fsck.com) 及 [Prime Radiant](https://primeradiant.com) 的其他成员构建。

- **Discord**：[加入我们](https://discord.gg/35wsABTejz)获取社区支持、提问和分享你用 Superpowers 构建的作品
- **Issues**：https://github.com/obra/superpowers/issues
- **发布公告**：[注册](https://primeradiant.com/superpowers/)以获取新版本通知
