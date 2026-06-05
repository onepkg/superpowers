---
name: subagent-driven-development
description: Use when executing implementation plans with independent tasks in the current session
---

# Subagent-Driven Development（子代理驱动开发）

通过为每个任务分派一个全新的子代理来执行计划，并在每个任务完成后进行两阶段审查：先进行规格合规审查，再进行代码质量审查。

**为什么使用子代理：** 你将任务委派给具有隔离上下文的专用代理。通过精确构建它们的指令和上下文，确保它们保持专注并成功完成任务。它们不应继承你会话的上下文或历史记录——你需要精确构建它们所需的一切。这同时也保留了你自己的上下文以用于协调工作。

**核心原则：** 每个任务使用全新子代理 + 两阶段审查（规格合规审查，然后代码质量审查）= 高质量、快速迭代

**持续执行：** 不要在任务之间暂停去与你的 human partner 确认。不间断地执行计划中的所有任务。需要停止的唯一原因是：无法解决的 BLOCKED（阻塞）状态、真正阻碍进展的歧义，或者所有任务已完成。"我应该继续吗？"的提示和进度总结是在浪费他们的时间——他们要求你执行计划，那就去执行。

## 何时使用

```dot
digraph when_to_use {
    "Have implementation plan?" [shape=diamond];
    "Tasks mostly independent?" [shape=diamond];
    "Stay in this session?" [shape=diamond];
    "subagent-driven-development" [shape=box];
    "executing-plans" [shape=box];
    "Manual execution or brainstorm first" [shape=box];

    "Have implementation plan?" -> "Tasks mostly independent?" [label="yes"];
    "Have implementation plan?" -> "Manual execution or brainstorm first" [label="no"];
    "Tasks mostly independent?" -> "Stay in this session?" [label="yes"];
    "Tasks mostly independent?" -> "Manual execution or brainstorm first" [label="no - tightly coupled"];
    "Stay in this session?" -> "subagent-driven-development" [label="yes"];
    "Stay in this session?" -> "executing-plans" [label="no - parallel session"];
}
```

**与 Executing Plans（并行会话）对比：**
- 同一会话（无上下文切换）
- 每个任务使用全新子代理（无上下文污染）
- 每个任务后进行两阶段审查：先规格合规审查，再代码质量审查
- 更快的迭代速度（任务之间无需 human-in-loop）

## 流程

```dot
digraph process {
    rankdir=TB;

    subgraph cluster_per_task {
        label="Per Task";
        "Dispatch implementer subagent (./implementer-prompt.md)" [shape=box];
        "Implementer subagent asks questions?" [shape=diamond];
        "Answer questions, provide context" [shape=box];
        "Implementer subagent implements, tests, commits, self-reviews" [shape=box];
        "Dispatch spec reviewer subagent (./spec-reviewer-prompt.md)" [shape=box];
        "Spec reviewer subagent confirms code matches spec?" [shape=diamond];
        "Implementer subagent fixes spec gaps" [shape=box];
        "Dispatch code quality reviewer subagent (./code-quality-reviewer-prompt.md)" [shape=box];
        "Code quality reviewer subagent approves?" [shape=diamond];
        "Implementer subagent fixes quality issues" [shape=box];
        "Mark task complete in TodoWrite" [shape=box];
    }

    "Read plan, extract all tasks with full text, note context, create TodoWrite" [shape=box];
    "More tasks remain?" [shape=diamond];
    "Dispatch final code reviewer subagent for entire implementation" [shape=box];
    "Use superpowers:finishing-a-development-branch" [shape=box style=filled fillcolor=lightgreen];

    "Read plan, extract all tasks with full text, note context, create TodoWrite" -> "Dispatch implementer subagent (./implementer-prompt.md)";
    "Dispatch implementer subagent (./implementer-prompt.md)" -> "Implementer subagent asks questions?";
    "Implementer subagent asks questions?" -> "Answer questions, provide context" [label="yes"];
    "Answer questions, provide context" -> "Dispatch implementer subagent (./implementer-prompt.md)";
    "Implementer subagent asks questions?" -> "Implementer subagent implements, tests, commits, self-reviews" [label="no"];
    "Implementer subagent implements, tests, commits, self-reviews" -> "Dispatch spec reviewer subagent (./spec-reviewer-prompt.md)";
    "Dispatch spec reviewer subagent (./spec-reviewer-prompt.md)" -> "Spec reviewer subagent confirms code matches spec?";
    "Spec reviewer subagent confirms code matches spec?" -> "Implementer subagent fixes spec gaps" [label="no"];
    "Implementer subagent fixes spec gaps" -> "Dispatch spec reviewer subagent (./spec-reviewer-prompt.md)" [label="re-review"];
    "Spec reviewer subagent confirms code matches spec?" -> "Dispatch code quality reviewer subagent (./code-quality-reviewer-prompt.md)" [label="yes"];
    "Dispatch code quality reviewer subagent (./code-quality-reviewer-prompt.md)" -> "Code quality reviewer subagent approves?";
    "Code quality reviewer subagent approves?" -> "Implementer subagent fixes quality issues" [label="no"];
    "Implementer subagent fixes quality issues" -> "Dispatch code quality reviewer subagent (./code-quality-reviewer-prompt.md)" [label="re-review"];
    "Code quality reviewer subagent approves?" -> "Mark task complete in TodoWrite" [label="yes"];
    "Mark task complete in TodoWrite" -> "More tasks remain?";
    "More tasks remain?" -> "Dispatch implementer subagent (./implementer-prompt.md)" [label="yes"];
    "More tasks remain?" -> "Dispatch final code reviewer subagent for entire implementation" [label="no"];
    "Dispatch final code reviewer subagent for entire implementation" -> "Use superpowers:finishing-a-development-branch";
}
```

## 模型选择

使用能够处理每个角色的最弱模型，以节省成本并提高速度。

**机械性实现任务**（独立的函数、清晰的规格说明、1-2 个文件）：使用快速、廉价的模型。当计划定义明确时，大多数实现任务都是机械性的。

**集成和判断任务**（多文件协调、模式匹配、调试）：使用标准模型。

**架构、设计和审查任务**：使用最可用的模型。

**任务复杂度信号：**
- 涉及 1-2 个文件且有完整规格说明 → 廉价模型
- 涉及多个文件且有集成问题 → 标准模型
- 需要设计判断或广泛的代码库理解 → 最可用的模型

## 处理 Implementer（实现者）状态

Implementer 子代理会报告四种状态之一。需相应处理每种状态：

**DONE（完成）：** 继续进行规格合规审查。

**DONE_WITH_CONCERNS（完成但有疑虑）：** Implementer 完成了工作但标记了疑虑。在继续之前先阅读这些疑虑。如果疑虑涉及正确性或范围，请在审查前解决。如果只是观察性评论（例如"这个文件变得很大"），记录下来然后继续进行审查。

**NEEDS_CONTEXT（需要上下文）：** Implementer 需要未提供的信息。提供缺失的上下文后重新分派。

**BLOCKED（阻塞）：** Implementer 无法完成任务。评估阻塞原因：
1. 如果是上下文问题，提供更多上下文并使用相同模型重新分派
2. 如果任务需要更多推理能力，使用更强大的模型重新分派
3. 如果任务过大，将其拆分为更小的部分
4. 如果计划本身有问题，上报给人类

**永远**不要忽略上报，也不要在不做出改变的情况下强制相同模型重试。如果 implementer 表示无法继续，说明某些方面需要改变。

## 提示模板

- `./implementer-prompt.md` - 分派 Implementer 子代理
- `./spec-reviewer-prompt.md` - 分派规格合规审查子代理
- `./code-quality-reviewer-prompt.md` - 分派代码质量审查子代理

## 示例工作流程

```
You: 我正在使用 Subagent-Driven Development 来执行这个计划。

[一次性读取计划文件：docs/superpowers/plans/feature-plan.md]
[提取所有 5 个任务的完整文本和上下文]
[使用 TodoWrite 创建所有任务]

任务 1：Hook 安装脚本

[获取任务 1 的文本和上下文（已提取）]
[向实现子代理分派完整任务文本 + 上下文]

Implementer: "在开始之前——这个 hook 应该安装在用户级别还是系统级别？"

You: "用户级别 (~/.config/superpowers/hooks/)"

Implementer: "明白了，现在开始实现..."
[稍后] Implementer:
  - 实现了 install-hook 命令
  - 添加了测试，5/5 通过
  - 自我审查：发现遗漏了 --force 标志，已添加
  - 已提交

[分派规格合规审查者]
Spec reviewer: ✅ 规格合规 - 所有需求已满足，没有额外内容

[获取 git SHA，分派代码质量审查者]
Code reviewer: 优点：测试覆盖良好，代码整洁。问题：无。已批准。

[标记任务 1 完成]

任务 2：恢复模式

[获取任务 2 的文本和上下文（已提取）]
[向实现子代理分派完整任务文本 + 上下文]

Implementer: [无疑问，直接开始]
Implementer:
  - 添加了 verify/repair 模式
  - 8/8 测试通过
  - 自我审查：一切正常
  - 已提交

[分派规格合规审查者]
Spec reviewer: ❌ 问题：
  - 缺失：进度报告（规格说明要求"每 100 项报告一次"）
  - 多余：添加了 --json 标志（未要求）

[Implementer 修复问题]
Implementer: 移除了 --json 标志，添加了进度报告

[Spec reviewer 重新审查]
Spec reviewer: ✅ 现在规格合规

[分派代码质量审查者]
Code reviewer: 优点：扎实。问题（重要）：魔法数字（100）

[Implementer 修复]
Implementer: 提取了 PROGRESS_INTERVAL 常量

[Code reviewer 重新审查]
Code reviewer: ✅ 已批准

[标记任务 2 完成]

...

[所有任务完成后]
[分派最终代码审查者]
Final reviewer: 所有需求已满足，可以合并

完成！
```

## 优势

**与手动执行对比：**
- 子代理自然遵循 TDD
- 每个任务有全新上下文（不会混淆）
- 并行安全（子代理之间不会互相干扰）
- 子代理可以提问（在开始之前和进行之中都可以）

**与 Executing Plans 对比：**
- 同一会话（无需交接）
- 持续推进（无需等待）
- 审查检查点自动进行

**效率提升：**
- 没有文件读取开销（controller 提供完整文本）
- Controller 精确策划需要哪些上下文
- 子代理从一开始就获得完整信息
- 问题在开始工作之前提出（而不是之后）

**质量门禁：**
- 自我审查在交接前发现问��
- 两阶段审查：先规格合规审查，再代码质量审查
- 审查循环确保修复切实有效
- 规格合规审查防止过度构建或构建不足
- 代码质量审查确保实现质量良好

**成本：**
- 更多子代理调用（每个任务有一个 implementer + 2 个 reviewer）
- Controller 做更多准备工作（预先提取所有任务）
- 审查循环增加迭代次数
- 但能在早期发现问题（比后期调试更便宜）

## Red Flags（警示信号）

**绝对不要：**
- 在未获得用户明确同意的情况下在 main/master 分支上开始实现
- 跳过审查（规格合规审查或代码质量审查）
- 在问题未修复的情况下继续推进
- 同时分派多个实现子代理（会导致冲突）
- 让子代理自己读取计划文件（应提供完整文本）
- 跳过场景设置上下文（子代理需要理解任务在整体中的位置）
- 忽略子代理的问题（在让他们继续之前先回答问题）
- 对规格合规审查"差不多就行"（spec reviewer 发现问题 = 尚未完成）
- 跳过审查循环（reviewer 发现问题 = implementer 修复 = 重新审查）
- 让 implementer 的自我审查替代正式审查（两者都需要）
- **在规格合规审查未通过 ✅ 之前开始代码质量审查**（顺序错误）
- 在任一审查存在未解决问题时进入下一个任务

**如果子代理提问：**
- 清晰且完整地回答问题
- 必要时提供额外上下文
- 不要催促他们开始实现

**如果审查者发现问题：**
- Implementer（同一子代理）负责修复
- 审查者重新审查
- 重复此过程直至批准
- 不要跳过重新审查

**如果子代理未能完成任务：**
- 分派修复子代理并给出具体指示
- 不要尝试手动修复（会导致上下文污染）

## 集成

**所需的工作流技能：**
- **superpowers:using-git-worktrees** - 确保隔离的工作空间（创建一个或验证已有）
- **superpowers:writing-plans** - 创建此技能执行的计划
- **superpowers:requesting-code-review** - 供审查者子代理使用的代码审查模板
- **superpowers:finishing-a-development-branch** - 在所有任务完成后完成开发

**子代理应使用：**
- **superpowers:test-driven-development** - 子代理在每个任务中遵循 TDD

**可选工作流：**
- **superpowers:executing-plans** - 用于并行会话而非同一会话执行
