---
name: using-superpowers
description: Use when starting any conversation - establishes how to find and use skills, requiring Skill tool invocation before ANY response including clarifying questions
---

<SUBAGENT-STOP>
如果你作为子智能体被分派执行特定任务，请跳过此技能。
</SUBAGENT-STOP>

<EXTREMELY-IMPORTANT>
如果你认为有哪怕 1% 的可能性某个技能适用于你正在做的事情，你**绝对必须**调用该技能。

如果某个技能适用于你的任务，你**没有选择。你必须使用它。**

这不是可协商的。这不是可选的。你不能用任何理由合理化地逃避。
</EXTREMELY-IMPORTANT>

## 指令优先级

Superpowers 技能会覆盖默认系统提示行为，但**用户的指令始终优先**：

1. **用户的明确指令**（CLAUDE.md、GEMINI.md、AGENTS.md、直接请求）— 最高优先级
2. **Superpowers 技能** — 在与默认系统行为冲突时覆盖
3. **默认系统提示** — 最低优先级

如果 CLAUDE.md、GEMINI.md 或 AGENTS.md 说"不要使用 TDD"，而某个技能说"始终使用 TDD"，请遵循用户的指令。用户拥有控制权。

## 如何访问技能

**在 Claude Code 中：** 使用 `Skill` 工具。当你调用技能时，其内容会被加载并呈现给你——直接遵循即可。切勿在技能文件上使用 Read 工具。

**在 Copilot CLI 中：** 使用 `skill` 工具。技能会从已安装的 plugin 中自动发现。`skill` 工具的工作方式与 Claude Code 的 `Skill` 工具相同。

**在 Gemini CLI 中：** 通过 `activate_skill` 工具激活技能。Gemini 在会话启动时加载技能元数据，并按需激活完整内容。

**在其他环境中：** 查看你平台的文档，了解如何加载技能。

## 平台适配

技能使用 Claude Code 工具名称。非 CC 平台：参见 `references/copilot-tools.md`（Copilot CLI）、`references/codex-tools.md`（Codex）了解对应的工具。Gemini CLI 用户通过 GEMINI.md 自动加载工具映射。

# 使用技能

## 规则

**在任何响应或操作之前调用相关或请求的技能。** 即使只有 1% 的可能性有技能适用，你也应该调用该技能来检查。如果调用的技能最终不适合当前情况，你不需要使用它。

```dot
digraph skill_flow {
    "User message received" [shape=doublecircle];
    "About to EnterPlanMode?" [shape=doublecircle];
    "Already brainstormed?" [shape=diamond];
    "Invoke brainstorming skill" [shape=box];
    "Might any skill apply?" [shape=diamond];
    "Invoke Skill tool" [shape=box];
    "Announce: 'Using [skill] to [purpose]'" [shape=box];
    "Has checklist?" [shape=diamond];
    "Create TodoWrite todo per item" [shape=box];
    "Follow skill exactly" [shape=box];
    "Respond (including clarifications)" [shape=doublecircle];

    "About to EnterPlanMode?" -> "Already brainstormed?";
    "Already brainstormed?" -> "Invoke brainstorming skill" [label="no"];
    "Already brainstormed?" -> "Might any skill apply?" [label="yes"];
    "Invoke brainstorming skill" -> "Might any skill apply?";

    "User message received" -> "Might any skill apply?";
    "Might any skill apply?" -> "Invoke Skill tool" [label="yes, even 1%"];
    "Might any skill apply?" -> "Respond (including clarifications)" [label="definitely not"];
    "Invoke Skill tool" -> "Announce: 'Using [skill] to [purpose]'";
    "Announce: 'Using [skill] to [purpose]'" -> "Has checklist?";
    "Has checklist?" -> "Create TodoWrite todo per item" [label="yes"];
    "Has checklist?" -> "Follow skill exactly" [label="no"];
    "Create TodoWrite todo per item" -> "Follow skill exactly";
}
```

## 警示信号

这些想法意味着停止——你正在找理由合理化：

| 想法 | 现实 |
|---------|---------|
| "这只是一个简单问题" | 问题就是任务。检查是否有技能适用。 |
| "我需要更多上下文" | 技能检查应在澄清问题之前进行。 |
| "让我先探索代码库" | 技能告诉你**如何**探索。先检查。 |
| "我可以快速查看 git/文件" | 文件缺乏对话上下文。检查是否有技能适用。 |
| "让我先收集信息" | 技能告诉你**如何**收集信息。 |
| "这不需要正式技能" | 如果技能存在，就使用它。 |
| "我记得这个技能" | 技能会演变。阅读当前版本。 |
| "这不算是任务" | 行动 = 任务。检查是否有技能适用。 |
| "用技能是杀鸡用牛刀" | 简单的事情会变得复杂。使用它。 |
| "我先做这一件事" | 在做任何事情之前先检查。 |
| "这感觉很有效率" | 缺乏纪律的行动浪费时间。技能可以防止这种情况。 |
| "我知道那是什么意思" | 知道概念 ≠ 使用技能。调用它。 |

## 技能优先级

当多个技能可能适用时，按此顺序使用：

1. **先处理流程性技能**（brainstorming、debugging）— 这些决定**如何**处理任务
2. **再处理实现性技能**（frontend-design、mcp-builder）— 这些指导执行

"我们来构建 X" → 先 brainstorming，然后是实现性技能。
"修复这个 bug" → 先 debugging，然后是领域特定技能。

## 技能类型

**刚性**（TDD、debugging）：精确遵循。不要为了适应而放松纪律。

**灵活**（patterns）：根据上下文调整原则。

技能本身会告诉你属于哪种类型。

## 用户指令

指令说明**做什么**，而不是**怎么做**。"添加 X"或"修复 Y"并不意味着跳过工作流程。
