# 文档审查系统实施计划

> **对于AI代理工作者：** 必需：使用 superpowers:subagent-driven-development（如果子代理可用）或 superpowers:executing-plans 来实施此计划。

**目标：** 在 brainstorming 和 writing-plans 技能中增加规范和计划文档审查循环。

**架构：** 在每个技能目录中创建审查者提示模板。修改技能文件，在文档创建后添加审查循环。使用 Task 工具配合通用子代理进行审查者分派。

**技术栈：** Markdown 技能文件，通过 Task 工具进行子代理分派

**规范文档：** docs/superpowers/specs/2026-01-22-document-review-system-design.md

---

## Chunk 1：规范文档审查者

此 chunk 将规范文档审查者添加到 brainstorming 技能中。

### 任务 1：创建规范文档审查者提示模板

**文件：**
- 创建：`skills/brainstorming/spec-document-reviewer-prompt.md`

- [ ] **步骤 1：** 创建审查者提示模板文件

```markdown
# 规范文档审查者提示模板

在分派规范文档审查者子代理时使用此模板。

**目的：** 验证规范文档是否完整、一致，并准备好进行实施计划。

**分派时机：** 规范文档写入 docs/superpowers/specs/ 之后

```
Task 工具（通用目的）：
  description: "审查规范文档"
  prompt: |
    你是一名规范文档审查者。验证此规范文档是否完整并准备好进行计划。

    **待审查的规范文档：** [SPEC_FILE_PATH]

    ## 需要检查的内容

    | 类别 | 检查项 |
    |----------|------------------|
    | 完整性 | TODO、占位符、"待定"、不完整的章节 |
    | 覆盖范围 | 缺失的错误处理、边缘情况、集成点 |
    | 一致性 | 内部矛盾、冲突的需求 |
    | 清晰度 | 模糊的需求 |
    | YAGNI | 未请求的功能、过度设计 |

    ## 关键要点

    特别需要重点检查：
    - 任何 TODO 标记或占位文本
    - 写着"以后再定义"或"等 X 完成后再规范"的章节
    - 明显比其他章节简略的部分

    ## 输出格式

    ## 规范审查结果

    **状态：** ✅ 已批准 | ❌ 发现问题

    **问题（如有）：**
    - [章节 X]：[具体问题] - [为什么重要]

    **建议（仅供参考）：**
    - [不影响批准的建议]
```

**审查者返回：** 状态、问题（如有）、建议

- [ ] **步骤 2：** 验证文件是否正确创建

运行：`cat skills/brainstorming/spec-document-reviewer-prompt.md | head -20`
预期：显示标头和目的部分

- [ ] **步骤 3：** 提交

```bash
git add skills/brainstorming/spec-document-reviewer-prompt.md
git commit -m "feat: add spec document reviewer prompt template"
```

---

### 任务 2：在 Brainstorming 技能中添加审查循环

**文件：**
- 修改：`skills/brainstorming/SKILL.md`

- [ ] **步骤 1：** 读取当前的 brainstorming 技能文件

运行：`cat skills/brainstorming/SKILL.md`

- [ ] **步骤 2：** 在"After the Design"之后添加审查循环部分

找到"After the Design"部分，在文档之后、实施之前添加新的"规范审查循环"部分：

```markdown
**规范审查循环：**
在编写规范文档之后：
1. 分派规范文档审查者子代理（参见 spec-document-reviewer-prompt.md）
2. 如果 ❌ 发现问题：
   - 修复规范文档中的问题
   - 重新分派审查者
   - 重复直到 ✅ 已批准
3. 如果 ✅ 已批准：继续实施准备

**审查循环指引：**
- 由编写规范文档的同一代理进行修复（保留上下文）
- 如果循环超过 5 次迭代，向上汇报给人类寻求指导
- 审查者的意见仅供参考——如果你认为反馈有误，可解释分歧原因
```

- [ ] **步骤 3：** 验证更改

运行：`grep -A 15 "Spec Review Loop" skills/brainstorming/SKILL.md`
预期：显示新的审查循环部分

- [ ] **步骤 4：** 提交

```bash
git add skills/brainstorming/SKILL.md
git commit -m "feat: add spec review loop to brainstorming skill"
```

---

## Chunk 2：计划文档审查者

此 chunk 将计划文档审查者添加到 writing-plans 技能中。

### 任务 3：创建计划文档审查者提示模板

**文件：**
- 创建：`skills/writing-plans/plan-document-reviewer-prompt.md`

- [ ] **步骤 1：** 创建审查者提示模板文件

```markdown
# 计划文档审查者提示模板

在分派计划文档审查者子代理时使用此模板。

**目的：** 验证计划 chunk 是否完整、与规范文档匹配，并且具有合适的任务分解。

**分派时机：** 每个计划 chunk 编写完成之后

```
Task 工具（通用目的）：
  description: "审查计划 chunk N"
  prompt: |
    你是一名计划文档审查者。验证此计划 chunk 是否完整并准备好进行实施。

    **待审查的计划 chunk：** [PLAN_FILE_PATH] - 仅 Chunk N
    **参考规范文档：** [SPEC_FILE_PATH]

    ## 需要检查的内容

    | 类别 | 检查项 |
    |----------|------------------|
    | 完整性 | TODO、占位符、不完整的任务、缺失的步骤 |
    | 规范对齐 | Chunk 覆盖了相关的规范需求，无范围蔓延 |
    | 任务分解 | 任务原子化、边界清晰、步骤可操作 |
    | 任务语法 | 任务和步骤使用复选框语法（`- [ ]`） |
    | Chunk 大小 | 每个 chunk 不超过 1000 行 |

    ## 关键要点

    特别需要重点检查：
    - 任何 TODO 标记或占位文本
    - 写着"类似 X"但没有实际内容的步骤
    - 不完整的任务定义
    - 缺失的验证步骤或预期输出

    ## 输出格式

    ## 计划审查 - Chunk N

    **状态：** ✅ 已批准 | ❌ 发现问题

    **问题（如有）：**
    - [任务 X, 步骤 Y]：[具体问题] - [为什么重要]

    **建议（仅供参考）：**
    - [不影响批准的建议]
```

**审查者返回：** 状态、问题（如有）、建议

- [ ] **步骤 2：** 验证文件是否已创建

运行：`cat skills/writing-plans/plan-document-reviewer-prompt.md | head -20`
预期：显示标头和目的部分

- [ ] **步骤 3：** 提交

```bash
git add skills/writing-plans/plan-document-reviewer-prompt.md
git commit -m "feat: add plan document reviewer prompt template"
```

---

### 任务 4：在 Writing-Plans 技能中添加审查循环

**文件：**
- 修改：`skills/writing-plans/SKILL.md`

- [ ] **步骤 1：** 读取当前的技能文件

运行：`cat skills/writing-plans/SKILL.md`

- [ ] **步骤 2：** 添加逐 chunk 审查部分

在"Execution Handoff"部分之前添加：

```markdown
## 计划审查循环

在完成计划的每个 chunk 之后：

1. 为当前 chunk 分派计划文档审查者子代理
   - 提供：chunk 内容、规范文档路径
2. 如果 ❌ 发现问题：
   - 修复 chunk 中的问题
   - 重新为该 chunk 分派审查者
   - 重复直到 ✅ 已批准
3. 如果 ✅ 已批准：继续下一个 chunk（如果是最后一个 chunk，则进入执行交接）

**Chunk 边界：** 使用 `## Chunk N: <名称>` 标题来界定 chunk。每个 chunk 应 ≤1000 行且在逻辑上自包含。
```

- [ ] **步骤 3：** 更新任务语法示例，使用复选框

将"Task Structure"部分改为显示复选框语法：

```markdown
### Task N: [组件名称]

- [ ] **步骤 1：** 编写失败的测试
  - 文件：`tests/path/test.py`
  ...
```

- [ ] **步骤 4：** 验证审查循环部分已添加

运行：`grep -A 15 "Plan Review Loop" skills/writing-plans/SKILL.md`
预期：显示新的审查循环部分

- [ ] **步骤 5：** 验证任务语法示例已更新

运行：`grep -A 5 "Task N:" skills/writing-plans/SKILL.md`
预期：显示复选框语法 `### Task N:`

- [ ] **步骤 6：** 提交

```bash
git add skills/writing-plans/SKILL.md
git commit -m "feat: add plan review loop and checkbox syntax to writing-plans skill"
```

---

## Chunk 3：更新计划文档标头

此 chunk 更新计划文档标头模板，引用新的复选框语法要求。

### 任务 5：在 Writing-Plans 技能中更新计划标头模板

**文件：**
- 修改：`skills/writing-plans/SKILL.md`

- [ ] **步骤 1：** 读取当前的计划标头模板

运行：`grep -A 20 "Plan Document Header" skills/writing-plans/SKILL.md`

- [ ] **步骤 2：** 更新标头模板，引用复选框语法

计划标头应注明任务和步骤使用复选框语法。更新标头注释：

```markdown
> **对于AI代理工作者：** 必需：使用 superpowers:subagent-driven-development（如果子代理可用）或 superpowers:executing-plans 来实施此计划。任务和步骤使用复选框（`- [ ]`）语法进行跟踪。
```

- [ ] **步骤 3：** 验证更改

运行：`grep -A 5 "For agentic workers:" skills/writing-plans/SKILL.md`
预期：显示更新后的标头，包含复选框语法说明

- [ ] **步骤 4：** 提交

```bash
git add skills/writing-plans/SKILL.md
git commit -m "docs: update plan header to reference checkbox syntax"
```
