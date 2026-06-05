# Visual Brainstorming 重构：浏览器展示与终端命令

**日期：** 2026-02-19
**状态：** 已批准
**范围：** `lib/brainstorm-server/`、`skills/brainstorming/visual-companion.md`、`tests/brainstorm-server/`

## 问题

在 visual brainstorming 过程中，Claude 以后台任务方式运行 `wait-for-feedback.sh` 并通过 `TaskOutput(block=true, timeout=600s)` 阻塞等待。这会完全占据 TUI——当 visual brainstorming 运行时，用户无法向 Claude 输入内容。浏览器成为唯一的输入通道。

Claude Code 的执行模型是基于回合（turn-based）的。Claude 无法在单个回合内同时监听两个通道。阻塞式的 `TaskOutput` 模式是一个错误的原语——它模拟了平台并不支持的事件驱动行为。

## 设计

### 核心模型

**浏览器 = 交互式展示。** 显示原型图，让用户点击选择选项。选择结果在服务端记录。

**终端 = 对话通道。** 始终畅通，始终可用。用户在此与 Claude 沟通。

### 循环流程

1. Claude 将 HTML 文件写入会话目录
2. 服务端通过 chokidar 检测到变化，通过 WebSocket 推送给浏览器刷新（不变）
3. Claude 结束其回合——告知用户查看浏览器并在终端中回复
4. 用户查看浏览器，可点击选择某个选项，然后在终端中输入反馈
5. 在下一个回合，Claude 读取 `$SCREEN_DIR/.events` 获取浏览器交互流（点击、选择），并与终端文本合并
6. 迭代或推进

没有后台任务。没有 `TaskOutput` 阻塞。没有轮询脚本。

### 关键删除：`wait-for-feedback.sh`

完全删除。其目的是桥接"服务端将事件记录到 stdout"和"Claude 需要接收这些事件"。`.events` 文件替代了它——服务端直接写入用户交互事件，Claude 使用平台提供的任何文件读取机制读取即可。

### 关键新增：`.events` 文件（每屏事件流）

服务端将所有用户交互事件写入 `$SCREEN_DIR/.events`，每行一个 JSON 对象。这为 Claude 提供了当前屏幕的完整交互流——不仅仅是最终选择，还包括用户的探索路径（点击了 A，然后 B，最终选定 C）。

用户探索选项后的示例内容：

```jsonl
{"type":"click","choice":"a","text":"Option A - Preset-First Wizard","timestamp":1706000101}
{"type":"click","choice":"c","text":"Option C - Manual Config","timestamp":1706000108}
{"type":"click","choice":"b","text":"Option B - Hybrid Approach","timestamp":1706000115}
```

- 在同一屏幕内仅追加写入。每个用户事件以新行的方式追加。
- 当 chokidar 检测到新的 HTML 文件（新屏幕推送时），该文件会被清空（删除），防止旧事件残留。
- 如果 Claude 读取时该文件不存在，则表示未发生浏览器交互——Claude 仅使用终端文本。
- 该文件仅包含用户事件（`click` 等），不包含服务端生命周期事件（`server-started`、`screen-added`）。这保持了文件的简洁和专注。
- Claude 可以读取完整事件流以理解用户的探索模式，也可以仅查看最后一个 `choice` 事件获取最终选择。

## 各文件变更

### `index.js`（服务端）

**A. 将用户事件写入 `.events` 文件。**

在 WebSocket 的 `message` 处理器中，在将事件记录到 stdout 之后：通过 `fs.appendFileSync` 将事件以 JSON 行格式追加到 `$SCREEN_DIR/.events`。仅写入用户交互事件（`source: 'user-event'` 的事件），不写入服务端生命周期事件。

**B. 新屏幕时清除 `.events`。**

在 chokidar 的 `add` 处理器中（检测到新的 `.html` 文件），删除 `$SCREEN_DIR/.events`（如果存在）。这是明确的"新屏幕"信号——比在 GET `/`（每次刷新都会触发）时清除更好。

**C. 替换 `wrapInFrame` 内容注入。**

当前的正则表达式锚定在 `<div class="feedback-footer">` 上，而该元素正在被移除。替换为注释占位符：移除 `#claude-content` 内现有的默认内容（`<h2>Visual Brainstorming</h2>` 和副标题段落），替换为单个 `<!-- CONTENT -->` 标记。内容注入变为 `frameTemplate.replace('<!-- CONTENT -->', content)`。更简单，且不会因模板格式变化而损坏。

### `frame-template.html`（UI 框架）

**移除：**
- `feedback-footer` div（文本域、发送按钮、标签、`.feedback-row`）
- 相关 CSS（`.feedback-footer`、`.feedback-footer label`、`.feedback-row` 及其内部的文本域和按钮样式）

**新增：**
- `#claude-content` 内的 `<!-- CONTENT -->` 占位符，替代默认文本
- 在原来 footer 位置的选择指示栏，有两种状态：
  - 默认："点击上方选项，然后返回终端"
  - 选择后："已选择 Option B —— 返回终端继续"
- 指示栏的 CSS（简洁，视觉权重与现有 header 相似）

**保持不变：**
- 带有"Brainstorm Companion"标题和连接状态的 header 栏
- `.main` 包装器和 `#claude-content` 容器
- 所有组件 CSS（`.options`、`.cards`、`.mockup`、`.split`、`.pros-cons`、占位符、模拟元素）
- 深色/浅色主题变量和媒体查询

### `helper.js`（客户端脚本）

**移除：**
- `sendToClaude()` 函数及"已发送至 Claude"的页面接管
- `window.send()` 函数（与已移除的发送按钮绑定）
- 表单提交处理器——在没有反馈文本域的情况下无用途，只会增加日志噪音
- 输入变更处理器——同样原因
- `pageshow` 事件监听器（原用于修复文本域持久化问题——现已不需要文本域）

**保留：**
- WebSocket 连接、重连逻辑、事件队列
- 重载处理器（服务端推送时执行 `window.location.reload()`）
- `window.toggleSelect()` 用于选择高亮
- `window.selectedChoice` 跟踪
- `window.brainstorm.send()` 和 `window.brainstorm.choice()`——这些与已移除的 `window.send()` 不同。它们调用 `sendEvent` 通过 WebSocket 记录到服务端。对自定义全文档页面有用。

**收窄：**
- 点击处理器：仅捕获 `[data-choice]` 的点击，而非所有按钮/链接。之前广泛捕获是因为浏览器是反馈通道；现在仅用于选择跟踪。

**新增：**
- 在 `data-choice` 点击时，更新选择指示栏文本以显示选中的选项。

**从 `window.brainstorm` API 中移除：**
- `brainstorm.sendToClaude`——不再存在

### `visual-companion.md`（Skill 指令）

**重写"循环流程"部分**，采用上述非阻塞流程。移除所有对以下内容的引用：
- `wait-for-feedback.sh`
- `TaskOutput` 阻塞
- 超时/重试逻辑（600 秒超时，30 分钟上限）
- 描述 `send-to-claude` JSON 的"用户反馈格式"部分

**替换为：**
- 新的循环流程（编写 HTML → 结束回合 → 用户在终端回复 → 读取 `.events` → 迭代）
- `.events` 文件格式文档
- 指导说明：终端消息是主要反馈；`.events` 提供额外的浏览器交互流作为补充上下文

**保留：**
- 服务端启动/关闭指令
- 内容片段与完整文档的选用指导
- CSS 类参考和可用组件
- 设计提示（按问题规模调整逼真度，每屏 2-4 个选项等）

### `wait-for-feedback.sh`

**完全删除。**

### `tests/brainstorm-server/server.test.js`

需要更新的测试：
- 测试断言 fragment 响应中存在 `feedback-footer`——更新为断言选择指示栏或 `<!-- CONTENT -->` 替换
- 测试断言 `helper.js` 包含 `send`——更新以反映收窄后的 API
- 测试断言使用了 `sendToClaude` CSS 变量——移除（函数不再存在）

## 平台兼容性

服务端代码（`index.js`、`helper.js`、`frame-template.html`）完全与平台无关——纯 Node.js 和浏览器 JavaScript。不包含任何 Claude Code 特定的引用。已在 Codex 上通过后台终端交互证明可用。

Skill 指令（`visual-companion.md`）是平台适配层。各平台的 Claude 使用自己的工具来启动服务端、读取 `.events` 等。非阻塞模型天然适用于各平台，因为它不依赖任何平台特定的阻塞原语。

## 这样设计带来的好处

- **TUI 在 visual brainstorming 期间始终保持响应**
- **混合输入**——在浏览器中点击 + 在终端中输入，自然融合
- **优雅降级**——浏览器不可用或用户未打开？终端仍然可用
- **更简洁的架构**——无需后台任务、无需轮询脚本、无需超时管理
- **跨平台**——同一套服务端代码适用于 Claude Code、Codex 以及任何未来平台

## 这样设计放弃的功能

- **纯浏览器反馈流程**——用户必须返回终端才能继续。选择指示栏会引导用户，但相比旧的点击-发送-等待流程多了一步。
- **浏览器内文本反馈**——文本域已移除。所有文本反馈通过终端进行。这是有意为之——终端作为文本输入通道比框架内的小文本域更合适。
- **浏览器发送后的即时响应**——旧系统中，用户点击发送后 Claude 会立即响应。现在用户在切换到终端的过程中会有一个间隙。实际上这只需几秒钟，而且用户可以在终端消息中补充更多上下文。
