---
name: brainstorming
description: "You MUST use this before any creative work - creating features, building components, adding functionality, or modifying behavior. Explores user intent, requirements and design before implementation."
---

# 将创意构思为设计方案

通过自然的协作对话，帮助将创意转化为完整的设计和规格说明。

首先了解当前项目上下文，然后逐个提出问题以完善创意。一旦你理解了要构建的内容，展示设计方案并获得用户批准。

<HARD-GATE>
在展示设计方案并获得用户批准之前，不得调用任何实施 skill、编写任何代码、搭建任何项目或采取任何实施行动。此规则适用于每个项目，无论其看似多么简单。
</HARD-GATE>

## 反模式："这太简单了，不需要设计"

每个项目都要经历这个过程。待办事项列表、单一功能工具、配置变更——无一例外。所谓"简单"的项目，恰恰是未经审视的假设导致最多无用功的地方。设计方案可以简短（对于真正简单的项目，几句话即可），但你必须展示并获得批准。

## 检查清单

你必须为以下各项创建一个任务，并按顺序完成：

1. **探索项目上下文**——检查文件、文档、最近的提交
2. **提供 visual companion**（如果主题涉及视觉问题）——这应该是独立的消息，不与澄清问题合并。请参见下面的 Visual Companion 部分。
3. **提出澄清问题**——每次一个，理解目的、约束和成功标准
4. **提出 2-3 种方案**——附利弊权衡和你的推荐
5. **展示设计方案**——按复杂度分节，每节获得用户批准
6. **编写设计文档**——保存到 `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` 并提交
7. **规格自审**——快速内联检查占位符、矛盾、歧义、范围（见下文）
8. **用户审阅书面规格**——请用户审阅规格文件后再继续
9. **过渡到实施**——调用 writing-plans skill 创建实施计划

## 流程

```dot
digraph brainstorming {
    "Explore project context" [shape=box];
    "Visual questions ahead?" [shape=diamond];
    "Offer Visual Companion\n(own message, no other content)" [shape=box];
    "Ask clarifying questions" [shape=box];
    "Propose 2-3 approaches" [shape=box];
    "Present design sections" [shape=box];
    "User approves design?" [shape=diamond];
    "Write design doc" [shape=box];
    "Spec self-review\n(fix inline)" [shape=box];
    "User reviews spec?" [shape=diamond];
    "Invoke writing-plans skill" [shape=doublecircle];

    "Explore project context" -> "Visual questions ahead?";
    "Visual questions ahead?" -> "Offer Visual Companion\n(own message, no other content)" [label="yes"];
    "Visual questions ahead?" -> "Ask clarifying questions" [label="no"];
    "Offer Visual Companion\n(own message, no other content)" -> "Ask clarifying questions";
    "Ask clarifying questions" -> "Propose 2-3 approaches";
    "Propose 2-3 approaches" -> "Present design sections";
    "Present design sections" -> "User approves design?";
    "User approves design?" -> "Present design sections" [label="no, revise"];
    "User approves design?" -> "Write design doc" [label="yes"];
    "Write design doc" -> "Spec self-review\n(fix inline)";
    "Spec self-review\n(fix inline)" -> "User reviews spec?";
    "User reviews spec?" -> "Write design doc" [label="changes requested"];
    "User reviews spec?" -> "Invoke writing-plans skill" [label="approved"];
}
```

**最终状态是调用 writing-plans。** 不要调用 frontend-design、mcp-builder 或任何其他实施 skill。brainstorming 之后唯一调用的 skill 是 writing-plans。

## 流程说明

**理解创意：**

- 首先检查当前项目状态（文件、文档、最近的提交）
- 在提出详细问题之前，评估范围：如果请求描述多个独立子系统（例如，"构建一个包含聊天、文件存储、结算和分析的平台"），立即指出。不要花时间细化一个需要先分解的项目细节。
- 如果项目太大，无法放入单一规格，帮助用户分解为子项目：有哪些独立的部分，它们之间如何关联，应按什么顺序构建？然后按照正常设计流程对第一个子项目进行 brainstorming。每个子项目都有自己独立的 规格 → 计划 → 实施 循环。
- 对于范围适当的项目，逐个提出问题以完善创意
- 尽可能优先使用选择题，但开放式问题也可以
- 每条消息只提一个问题——如果一个主题需要更多探索，将其拆分为多个问题
- 专注于理解：目的、约束、成功标准

**探索方案：**

- 提出 2-3 种不同方案，附利弊权衡
- 以对话方式呈现选项，附上你的推荐和理由
- 以你推荐的选项开头并解释原因

**展示设计方案：**

- 一旦你确信理解了要构建的内容，展示设计方案
- 根据复杂度调整每节的篇幅：简单的几句话即可，复杂的可使用 200-300 字
- 每节展示后询问是否合理
- 涵盖：架构、组件、数据流、错误处理、测试
- 随时准备回头澄清不明确的地方

**为独立性和清晰性而设计：**

- 将系统分解为较小的单元，每个单元有单一明确的职责，通过定义良好的接口通信，可以独立理解和测试
- 对于每个单元，你应该能够回答：它做什么、如何使用、依赖什么？
- 能否在不需要阅读内部实现的情况下理解一个单元的功能？能否在不破坏调用方的情况下更改内部实现？如果不能，边界需要改进。
- 较小、边界清晰的单元也更容易让你处理——你能更好地推理能一次性放入上下文的代码，当文件专注时你的编辑也更可靠。当文件变得庞大时，这通常是它在做太多事情的一个信号。

**在现有代码库中工作：**

- 在提出变更之前先探索当前结构。遵循现有模式。
- 如果现有代码存在影响工作的问题（例如文件变得过于庞大、边界不清晰、职责混乱），将针对性的改进作为设计的一部分——就像一个优秀开发者会改进他们正在处理的代码一样。
- 不要提出无关的重构。专注于服务于当前目标的内容。

## 设计完成后

**文档：**

- 将验证后的设计（规格）保存到 `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`
  - （如果用户偏好其他规格文档位置，则覆盖此默认路径）
- 如果可用，使用 elements-of-style:writing-clearly-and-concisely skill
- 将设计文档提交到 git

**规格自审：**
编写规格文档后，以全新视角审视它：

1. **占位符扫描：** 是否有"TBD"、"TODO"、不完整的部分或模糊的需求？修复它们。
2. **内部一致性：** 各节之间是否有矛盾？架构是否与功能描述匹配？
3. **范围检查：** 是否足够聚焦以作为一个实施计划，还是需要进一步分解？
4. **歧义检查：** 是否有需求可以有两种不同的解释？如果有，选择一种并明确说明。

内联修复任何问题。无需重新审查——只需修复并继续。

**用户审阅关卡：**
规格审查循环通过后，请用户审阅书面规格再继续：

> "规格已编写并提交到 `<path>`。请审阅，如果你希望在开始编写实施计划之前做任何更改，请告诉我。"

等待用户的回复。如果他们要求修改，进行修改并重新运行规格审查循环。只有在用户批准后才能继续。

**实施：**

- 调用 writing-plans skill 创建详细的实施计划
- 不要调用任何其他 skill。writing-plans 是下一步。

## 关键原则

- **每次一个问题**——不要用多个问题让人应接不暇
- **优先使用选择题**——尽可能比开放式问题更容易回答
- **严格执行 YAGNI**——从所有设计中移除不需要的功能
- **探索替代方案**——在确定前始终提出 2-3 种方案
- **渐进式验证**——展示设计，获得批准后再继续
- **保持灵活**——当某些内容不清晰时，回头澄清

## Visual Companion

一个基于浏览器的伴侣工具，用于在 brainstorming 过程中展示原型图、图表和视觉选项。作为工具提供——而非模式。接受 companion 意味着在适合视觉处理的问题上可以使用它；但并不意味着每个问题都通过浏览器进行。

**提供 companion：** 当你预计接下来的问题会涉及视觉内容（原型图、布局、图表）时，提供一次以征得同意：
> "我们正在处理的一些内容，如果我能通过网页浏览器向你展示，可能会更容易解释。我可以准备原型图、图表、对比和其他视觉效果。这个功能还比较新，可能会消耗较多的 token。想试试吗？（需要打开一个本地 URL）"

**此邀请必须是独立的消息。** 不要将其与澄清问题、上下文摘要或任何其他内容合并。消息中应仅包含上述邀请内容，不得有其他内容。在继续之前等待用户的回复。如果他们拒绝，则继续纯文本的 brainstorming。

**逐问题决策：** 即使用户已接受，也应对每个问题决定是否使用浏览器或终端。判断标准：**用户通过查看是否比通过阅读能更好地理解这个问题？**

- **使用浏览器**展示本质上是视觉的内容——原型图、线框图、布局对比、架构图、并排视觉设计
- **使用终端**展示文本性内容——需求问题、概念选择、利弊清单、A/B/C/D 文本选项、范围决策

关于 UI 主题的问题并不自动就是视觉问题。"在这个上下文中，personality 意味着什么？"是一个概念性问题——使用终端。"哪种向导布局更好？"是一个视觉问题——使用浏览器。

如果他们同意使用 companion，在继续之前阅读详细指南：
`skills/brainstorming/visual-companion.md`
