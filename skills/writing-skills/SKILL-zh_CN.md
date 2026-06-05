---
name: writing-skills
description: Use when creating new skills, editing existing skills, or verifying skills work before deployment
---

# 编写 Skill

## 概述

**编写 skill 就是将测试驱动开发应用于流程文档。**

**个人 skill 存放在特定于 agent 的目录中（Claude Code 为 `~/.claude/skills`，Codex 为 `~/.agents/skills/`）**

你编写测试用例（带子 agent 的压力场景），观察它们失败（基线行为），编写 skill（文档），观察测试通过（agent 遵守），然后重构（堵上漏洞）。

**核心原则：** 如果你没有亲眼目睹 agent 在没有 skill 的情况下失败，你就不知道这个 skill 是否教会了正确的东西。

**必需背景：** 在使用此 skill 之前，你**必须**理解 superpowers:test-driven-development。该 skill 定义了基本的 RED-GREEN-REFACTOR 循环。本 skill 将 TDD 适配到文档编写。

**官方指南：** 有关 Anthropic 官方的 skill 编写最佳实践，请参阅 anthropic-best-practices.md。本文档提供了额外的模式和指南，补充了本 skill 中以 TDD 为重点的方法。

## 什么是 Skill

**skill** 是关于经过验证的技术、模式或工具的参考指南。Skill 帮助未来的 Claude 实例找到并应用有效的方法。

**Skill 是：** 可复用的技术、模式、工具、参考指南

**Skill 不是：** 关于你如何解决过一次问题的叙述

## Skill 的 TDD 映射

| TDD 概念 | Skill 创建 |
|-------------|----------------|
| **测试用例** | 带子 agent 的压力场景 |
| **生产代码** | Skill 文档（SKILL.md） |
| **测试失败（RED）** | Agent 在没有 skill 时违反规则（基线） |
| **测试通过（GREEN）** | Agent 在有 skill 时遵守规则 |
| **重构** | 在保持合规的同时堵上漏洞 |
| **先写测试** | 在编写 skill 之前运行基线场景 |
| **观察失败** | 记录 agent 使用的确切辩解理由 |
| **最小化代码** | 编写仅针对那些特定违规行为的 skill |
| **观察通过** | 验证 agent 现在遵守规则 |
| **重构循环** | 发现新的辩解理由 → 堵上漏洞 → 重新验证 |

整个 skill 创建过程遵循 RED-GREEN-REFACTOR。

## 何时创建 Skill

**在以下情况创建：**
- 该技术对你来说不是直观易懂的
- 你会跨项目再次引用它
- 该模式适用广泛（非项目特定）
- 其他人会受益

**不要为以下情况创建：**
- 一次性解决方案
- 其他地方已有完善文档的标准实践
- 项目特定的约定（放入 CLAUDE.md）
- 机械性约束（如果可以用正则表达式/验证来强制执行，就自动化——把文档留给需要判断的情况）

## Skill 类型

### 技术（Technique）
具有可遵循步骤的具体方法（condition-based-waiting、root-cause-tracing）

### 模式（Pattern）
思考问题的方式（flatten-with-flags、test-invariants）

### 参考（Reference）
API 文档、语法指南、工具文档（office docs）

## 目录结构

```
skills/
  skill-name/
    SKILL.md              # 主要参考（必需）
    supporting-file.*     # 仅在需要时添加
```

**扁平命名空间** - 所有 skill 位于一个可搜索的命名空间中

**以下情况使用单独文件：**
1. **大量参考**（100+ 行）- API 文档、全面语法
2. **可复用工具** - 脚本、实用程序、模板

**以下内容保持内联：**
- 原则和概念
- 代码模式（< 50 行）
- 其他所有内容

## SKILL.md 结构

**前置元数据（YAML）：**
- 两个必填字段：`name` 和 `description`（参见 [agentskills.io/specification](https://agentskills.io/specification) 了解所有支持字段）
- 总计最多 1024 个字符
- `name`：仅使用字母、数字和连字符（无括号、特殊字符）
- `description`：第三人称，**仅**描述何时使用（不是它做什么）
  - 以"Use when..."开头，专注于触发条件
  - 包含具体的症状、情境和上下文
  - **永远不要总结 skill 的流程或工作流**（参见 CSO 部分了解原因）
  - 如可能，保持在 500 字符以内

```markdown
---
name: Skill-Name-With-Hyphens
description: Use when [specific triggering conditions and symptoms]
---

# Skill Name

## Overview
这是什么？用 1-2 句话说明核心原则。

## When to Use
[如果决策不明显，使用小型内联流程图]

列出症状和用例的要点
何时不要使用

## Core Pattern（适用于技术/模式）
修改前后代码对比

## Quick Reference
用于快速查阅常见操作的表格或要点

## Implementation
简单模式使用内联代码
大量参考或可复用工具使用文件链接

## Common Mistakes
出错的地方 + 修复方法

## Real-World Impact（可选）
具体成果
```

## Claude 搜索优化（CSO）

**对发现至关重要：** 未来的 Claude 需要**找到**你的 skill

### 1. 丰富的描述字段

**目的：** Claude 读取描述来决定为给定任务加载哪些 skill。让它回答："我现在应该读这个 skill 吗？"

**格式：** 以"Use when..."开头，专注于触发条件

**关键：描述 = 何时使用，不是 skill 做什么**

描述应**只**描述触发条件。不要在描述中总结 skill 的流程或工作流。

**为什么这很重要：** 测试表明，当描述总结了 skill 的工作流程时，Claude 可能会遵循描述而不是阅读完整的 skill 内容。一个描述为"在任务之间进行代码审查"的 skill 导致 Claude 只做了一次审查，即使 skill 的流程图明确显示了两阶段审查流程（先规范合规，后代码质量）。

当描述改为只是"在执行为具有独立任务实现计划时使用"（没有工作流程摘要），Claude 正确地阅读了流程图并遵循了两阶段审查流程。

**陷阱：** 总结工作流程的描述会创建一条 Claud e会走的捷径。Skill 主体变成了 Claude 跳过的文档。

```yaml
# ❌ 错误：总结工作流程 - Claude 可能会遵循此描述而不阅读 skill
description: Use when executing plans - dispatches subagent per task with code review between tasks

# ❌ 错误：过多流程细节
description: Use for TDD - write test first, watch it fail, write minimal code, refactor

# ✅ 正确：仅触发条件，无工作流程摘要
description: Use when executing implementation plans with independent tasks in the current session

# ✅ 正确：仅触发条件
description: Use when implementing any feature or bugfix, before writing implementation code
```

**内容：**
- 使用具体的触发条件、症状和表明此 skill 适用的情况
- 描述*问题*（竞态条件、不一致行为），而不是*特定于语言的症状*（setTimeout、sleep）
- 保持触发条件与技术无关，除非 skill 本身是特定于技术的
- 如果 skill 是特定于技术的，在触发条件中明确说明
- 以第三人称书写（会注入到系统提示中）
- **永远不要总结 skill 的流程或工作流**

```yaml
# ❌ 错误：过于抽象、模糊，未包含何时使用
description: For async testing

# ❌ 错误：第一人称
description: I can help you with async tests when they're flaky

# ❌ 错误：提到技术但 skill 并非特定于该技术
description: Use when tests use setTimeout/sleep and are flaky

# ✅ 正确：以"Use when"开头，描述问题，无工作流程
description: Use when tests have race conditions, timing dependencies, or pass/fail inconsistently

# ✅ 正确：特定于技术的 skill，带有明确的触发条件
description: Use when using React Router and handling authentication redirects
```

### 2. 关键词覆盖

使用 Claude 可能会搜索的词语：
- 错误消息："Hook timed out"、"ENOTEMPTY"、"race condition"
- 症状："flaky"、"hanging"、"zombie"、"pollution"
- 同义词："timeout/hang/freeze"、"cleanup/teardown/afterEach"
- 工具：实际命令、库名、文件类型

### 3. 描述性命名

**使用主动语态，动词优先：**
- ✅ `creating-skills` 而非 `skill-creation`
- ✅ `condition-based-waiting` 而非 `async-test-helpers`

### 4. Token 效率（关键）

**问题：** getting-started 和经常被引用的 skill 会被加载到**每个**对话中。每个 token 都很重要。

**目标字数：**
- getting-started 工作流：每个 <150 词
- 经常加载的 skill：总计 <200 词
- 其他 skill：<500 词（仍然要简洁）

**技巧：**

**将细节移到工具帮助中：**
```bash
# ❌ 错误：在 SKILL.md 中记录所有标志
search-conversations supports --text, --both, --after DATE, --before DATE, --limit N

# ✅ 正确：引用 --help
search-conversations supports multiple modes and filters. Run --help for details.
```

**使用交叉引用：**
```markdown
# ❌ 错误：重复工作流细节
When searching, dispatch subagent with template...
[20 lines of repeated instructions]

# ✅ 正确：引用其他 skill
Always use subagents (50-100x context savings). REQUIRED: Use [other-skill-name] for workflow.
```

**压缩示例：**
```markdown
# ❌ 错误：冗长的示例（42 词）
your human partner: "How did we handle authentication errors in React Router before?"
You: I'll search past conversations for React Router authentication patterns.
[Dispatch subagent with search query: "React Router authentication error handling 401"]

# ✅ 正确：最小化示例（20 词）
Partner: "How did we handle auth errors in React Router?"
You: Searching...
[Dispatch subagent → synthesis]
```

**消除冗余：**
- 不要重复交叉引用的 skill 中已有的内容
- 不要解释从命令中显而易见的内容
- 不要包含同一模式的多个示例

**验证：**
```bash
wc -w skills/path/SKILL.md
# getting-started workflows: aim for <150 each
# Other frequently-loaded: aim for <200 total
```

**按你做的事情或核心理念命名：**
- ✅ `condition-based-waiting` > `async-test-helpers`
- ✅ `using-skills` 而非 `skill-usage`
- ✅ `flatten-with-flags` > `data-structure-refactoring`
- ✅ `root-cause-tracing` > `debugging-techniques`

**动名词（-ing）适用于流程：**
- `creating-skills`、`testing-skills`、`debugging-with-logs`
- 主动态，描述你正在执行的动作

### 4. 交叉引用其他 Skill

**当编写引用其他 skill 的文档时：**

仅使用 skill 名称，并带有明确的必需标记：
- ✅ 正确：`**REQUIRED SUB-SKILL:** Use superpowers:test-driven-development`
- ✅ 正确：`**REQUIRED BACKGROUND:** You MUST understand superpowers:systematic-debugging`
- ❌ 错误：`See skills/testing/test-driven-development`（不清楚是否必需）
- ❌ 错误：`@skills/testing/test-driven-development/SKILL.md`（强制加载，消耗上下文）

**为什么不用 @ 链接：** `@` 语法会立即强制加载文件，在你需要它们之前就消耗 200k+ 上下文。

## 流程图用法

```dot
digraph when_flowchart {
    "Need to show information?" [shape=diamond];
    "Decision where I might go wrong?" [shape=diamond];
    "Use markdown" [shape=box];
    "Small inline flowchart" [shape=box];

    "Need to show information?" -> "Decision where I might go wrong?" [label="yes"];
    "Decision where I might go wrong?" -> "Small inline flowchart" [label="yes"];
    "Decision where I might go wrong?" -> "Use markdown" [label="no"];
}
```

**仅在以下情况使用流程图：**
- 不明显的决策点
- 你可能过早停止的流程循环
- "何时使用 A 与 B"的决策

**永远不要将流程图用于：**
- 参考材料 → 表格、列表
- 代码示例 → Markdown 代码块
- 线性说明 → 编号列表
- 没有语义含义的标签（step1、helper2）

参见 @graphviz-conventions.dot 了解 graphviz 样式规则。

**为你的合作伙伴可视化：** 使用此目录中的 `render-graphs.js` 将 skill 的流程图渲染为 SVG：
```bash
./render-graphs.js ../some-skill           # 每个图表单独渲染
./render-graphs.js ../some-skill --combine # 所有图表合并到一个 SVG
```

## 代码示例

**一个优秀的示例胜过许多平庸的示例**

选择最相关的语言：
- 测试技术 → TypeScript/JavaScript
- 系统调试 → Shell/Python
- 数据处理 → Python

**好的示例：**
- 完整且可运行
- 注释良好，说明**为什么**
- 来自真实场景
- 清晰展示模式
- 可直接适配（不是通用模板）

**不要：**
- 用 5+ 种语言实现
- 创建填空模板
- 编写人为编造的示例

你擅长移植——一个优秀的示例就足够了。

## 文件组织

### 自包含 Skill
```
defense-in-depth/
  SKILL.md    # 所有内容内联
```
适用场景：所有内容都能容纳，无需大量参考

### 带有可复用工具的 Skill
```
condition-based-waiting/
  SKILL.md    # 概述 + 模式
  example.ts  # 可直接适配的工作辅助工具
```
适用场景：工具是可复用的代码，而不仅仅是叙述

### 带有大量参考的 Skill
```
pptx/
  SKILL.md       # 概述 + 工作流
  pptxgenjs.md   # 600 行 API 参考
  ooxml.md       # 500 行 XML 结构
  scripts/       # 可执行工具
```
适用场景：参考材料太大无法内联

## 铁律（与 TDD 相同）

```
NO SKILL WITHOUT A FAILING TEST FIRST
```

这适用于**新** skill 和**编辑**现有 skill。

在测试之前写了 skill？删除它。重新开始。
编辑了 skill 而没有测试？同样的违规。

**无例外：**
- 不适用于"简单添加"
- 不适用于"只是增加一个章节"
- 不适用于"文档更新"
- 不要保留未经测试的更改作为"参考"
- 不要在运行测试时"调整"
- 删除就是删除

**必需背景：** superpowers:test-driven-development skill 解释了为什么这很重要。同样的原则适用于文档。

## 测试所有 Skill 类型

不同类型的 skill 需要不同的测试方法：

### 纪律执行型 Skill（规则/要求）

**示例：** TDD、verification-before-completion、designing-before-coding

**测试方法：**
- 学术问题：他们理解规则吗？
- 压力场景：他们在压力下会遵守吗？
- 多重压力组合：时间 + 沉没成本 + 疲惫
- 识别辩解理由并添加明确的对抗内容

**成功标准：** Agent 在最大压力下遵循规则

### 技术型 Skill（操作指南）

**示例：** condition-based-waiting、root-cause-tracing、defensive-programming

**测试方法：**
- 应用场景：他们能正确应用该技术吗？
- 变体场景：他们能处理边界情况吗？
- 信息缺失测试：说明中是否存在空白？

**成功标准：** Agent 成功将技术应用到新场景

### 模式型 Skill（心智模型）

**示例：** reducing-complexity、information-hiding concepts

**测试方法：**
- 识别场景：他们能识别模式何时适用吗？
- 应用场景：他们能使用心智模型吗？
- 反例：他们知道何时**不**适用吗？

**成功标准：** Agent 正确识别何时/如何应用模式

### 参考型 Skill（文档/API）

**示例：** API 文档、命令参考、库指南

**测试方法：**
- 检索场景：他们能找到正确的信息吗？
- 应用场景：他们能正确使用找到的内容吗？
- 空白测试：常见用例是否覆盖？

**成功标准：** Agent 找到并正确应用参考信息

## 跳过测试的常见辩解理由

| 借口 | 现实 |
|--------|---------|
| "Skill 明显很清楚" | 对你清楚 ≠ 对其他 agent 清楚。进行测试。 |
| "这只是个参考" | 参考材料可能有空白、不清晰的部分。测试检索。 |
| "测试是过度工程" | 未经测试的 skill 有问题。总是。15 分钟测试节省数小时。 |
| "如果出现问题我会测试" | 问题 = agent 无法使用 skill。在部署之前测试。 |
| "测试太繁琐了" | 测试比在生产中调试糟糕的 skill 更不繁琐。 |
| "我有信心它很好" | 过度自信保证会有问题。无论如何都要测试。 |
| "学术评审就足够了" | 阅读 ≠ 使用。测试应用场景。 |
| "没时间测试" | 部署未经测试的 skill 以后会浪费更多时间来修复它。 |

**所有这些都意味着：在部署之前测试。无例外。**

## 让 Skill 能够抵御辩解理由

执行纪律的 skill（如 TDD）需要能够抵御辩解理由。Agent 很聪明，在压力下会找到漏洞。

**心理学说明：** 理解说服技巧为什么有效，有助于你系统性地应用它们。参见 persuasion-principles.md 了解权威、承诺、稀缺性、社会认同和统一原则的研究基础（Cialdini, 2021; Meincke et al., 2025）。

### 明确堵上每个漏洞

不要只说规则——要禁止特定的变通方法：

<Bad>
```markdown
Write code before test? Delete it.
```
</Bad>

<Good>
```markdown
Write code before test? Delete it. Start over.

**No exceptions:**
- Don't keep it as "reference"
- Don't "adapt" it while writing tests
- Don't look at it
- Delete means delete
```
</Good>

### 处理"精神与字面"的争论

尽早添加基本原则：

```markdown
**Violating the letter of the rules is violating the spirit of the rules.**
```

这可以切断整类"我在遵循精神"的辩解理由。

### 构建辩解理由表格

从基线测试中捕获辩解理由（参见下面的测试部分）。Agent 提出的每个借口都要放入表格：

```markdown
| Excuse | Reality |
|--------|---------|
| "Too simple to test" | Simple code breaks. Test takes 30 seconds. |
| "I'll test after" | Tests passing immediately prove nothing. |
| "Tests after achieve same goals" | Tests-after = "what does this do?" Tests-first = "what should this do?" |
```

### 创建红旗清单

让 agent 在辩解时容易自我检查：

```markdown
## Red Flags - STOP and Start Over

- Code before test
- "I already manually tested it"
- "Tests after achieve the same purpose"
- "It's about spirit not ritual"
- "This is different because..."

**All of these mean: Delete code. Start over with TDD.**
```

### 更新 CSO 以包含违规症状

在描述中添加：你即将违反规则的症状：

```yaml
description: use when implementing any feature or bugfix, before writing implementation code
```

## Skill 的 RED-GREEN-REFACTOR

遵循 TDD 循环：

### RED：编写失败测试（基线）

在**没有** skill 的情况下使用子 agent 运行压力场景。记录确切行为：
- 他们做了什么选择？
- 他们使用了哪些辩解理由（逐字记录）？
- 哪些压力触发了违规？

这是"观察测试失败"——你必须在编写 skill 之前看到 agent 自然的行为。

### GREEN：编写最小化 Skill

编写解决那些特定辩解理由的 skill。不要为假设的情况添加额外内容。

**使用** skill 运行相同场景。Agent 现在应该遵守。

### REFACTOR：堵上漏洞

Agent 找到了新的辩解理由？添加明确的对抗内容。重新测试直到无懈可击。

**测试方法：** 参见 @testing-skills-with-subagents.md 了解完整的测试方法：
- 如何编写压力场景
- 压力类型（时间、沉没成本、权威、疲惫）
- 系统性堵上漏洞
- 元测试技术

## 反模式

### ❌ 叙述性示例
"In session 2025-10-03, we found empty projectDir caused..."
**为什么不好：** 过于具体，不可复用

### ❌ 多语言稀释
example-js.js、example-py.py、example-go.go
**为什么不好：** 质量平庸，维护负担

### ❌ 流程图中包含代码
```dot
step1 [label="import fs"];
step2 [label="read file"];
```
**为什么不好：** 无法复制粘贴，难以阅读

### ❌ 通用标签
helper1、helper2、step3、pattern4
**为什么不好：** 标签应有语义含义

## 停止：在进入下一个 Skill 之前

**在编写任何 skill 之后，你必*须*停止并完成部署流程。**

**不要：**
- 批量创建多个 skill 而不逐个测试
- 在当前 skill 验证完成之前进入下一个 skill
- 因为"批处理更高效"而跳过测试

**以下部署检查清单对每个 skill 都是强制性的。**

部署未经测试的 skill = 部署未经测试的代码。这是违反质量标准的。

## Skill 创建检查清单（TDD 适配版）

**重要：使用 TodoWrite 为下方每个检查清单项创建 todo。**

**RED 阶段 - 编写失败测试：**
- [ ] 创建压力场景（纪律型 skill 需要 3 种以上压力组合）
- [ ] 在没有 skill 的情况下运行场景 - 逐字记录基线行为
- [ ] 识别辩解理由/失败的模式

**GREEN 阶段 - 编写最小化 Skill：**
- [ ] 名称仅使用字母、数字、连字符（无括号/特殊字符）
- [ ] YAML 前置元数据包含必填的 `name` 和 `description` 字段（最多 1024 字符；参见[规范](https://agentskills.io/specification)）
- [ ] 描述以"Use when..."开头并包含具体触发条件/症状
- [ ] 描述以第三人称书写
- [ ] 全文包含关键词以便搜索（错误、症状、工具）
- [ ] 清晰的概述，包含核心原则
- [ ] 解决 RED 阶段识别的特定基线失败
- [ ] 代码内联或链接到单独文件
- [ ] 一个优秀示例（非多语言）
- [ ] 使用 skill 运行场景 - 验证 agent 现在遵守规则

**REFACTOR 阶段 - 堵上漏洞：**
- [ ] 识别测试中发现的新辩解理由
- [ ] 添加明确的对抗内容（如果是纪律型 skill）
- [ ] 从所有测试迭代中构建辩解理由表格
- [ ] 创建红旗清单
- [ ] 重新测试直到无懈可击

**质量检查：**
- [ ] 仅当决策不明显时使用小型流程图
- [ ] 快速参考表格
- [ ] 常见错误章节
- [ ] 没有叙述性故事
- [ ] 仅工具或大量参考使用支持文件

**部署：**
- [ ] 将 skill 提交到 git 并推送到你的 fork（如果已配置）
- [ ] 考虑通过 PR 贡献回来（如果具有广泛实用性）

## 发现工作流

未来的 Claude 如何找到你的 skill：

1. **遇到问题**（"测试不稳定"）
3. **找到 SKILL**（描述匹配）
4. **扫描概述**（这相关吗？）
5. **阅读模式**（快速参考表格）
6. **加载示例**（仅在实现时）

**针对此流程进行优化** - 尽早且频繁地放置可搜索的术语。

## 总结

**创建 skill 就是将 TDD 应用于流程文档。**

同样的铁律：没有 skill 可以在没有先通过失败测试的情况下创建。
同样的循环：RED（基线）→ GREEN（编写 skill）→ REFACTOR（堵上漏洞）。
同样的好处：更好的质量，更少的意外，无懈可击的结果。

如果你遵循代码的 TDD，那么也要遵循 skill 的 TDD。这是同样的纪律应用于文档。
