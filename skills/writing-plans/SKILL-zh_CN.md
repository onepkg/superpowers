---
name: writing-plans
description: Use when you have a spec or requirements for a multi-step task, before touching code
---

# Writing Plans

## Overview

编写全面的实施计划，假设工程师对我们代码库零上下文且品味存疑。记录他们需要知道的一切：每个任务涉及哪些文件、代码、测试、可能需要查阅的文档、如何进行测试。将整个计划分解为小而可执行的任务。遵循 DRY、YAGNI、TDD 原则，频繁提交。

假设他们是熟练的开发者，但对我们的工具集和问题领域几乎一无所知。同时假设他们不太擅长设计良好的测试。

**开始时声明：** "I'm using the writing-plans skill to create the implementation plan."

**上下文：** 如果在隔离的 worktree 中工作，则应在执行时通过 `superpowers:using-git-worktrees` 技能创建该 worktree。

**保存计划至：** `docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md`
- （用户对计划位置的偏好会覆盖此默认值）

## Scope Check

如果 spec 涵盖多个独立的子系统，则应在 brainstorming 期间已将其拆分为子项目 spec。如果没有，建议将其拆分为独立的计划——每个子系统一个。每个计划应能独立产出可工作、可测试的软件。

## File Structure

在定义任务之前，规划出哪些文件将被创建或修改，以及每个文件的职责。这是分解决策最终确定的地方。

- 设计具有清晰边界和明确定义接口的单元。每个文件应有单一的明确职责。
- 当你可以在上下文中同时容纳代码时，推理效果最佳；当文件聚焦时，你的编辑也更可靠。优先选择较小、聚焦的文件而非过大的文件。
- 一起变更的文件应放置在一起。按职责拆分，而非按技术层次。
- 在现有代码库中，遵循已有模式。如果代码库使用大型文件，不要单方面重组——但如果你正在修改的文件变得臃肿，在计划中包含拆分是合理的。

此结构指导任务分解。每个任务应产生独立的、有意义的变更。

## Bite-Sized Task Granularity

**每一步是一个操作（2-5 分钟）：**
- "Write the failing test" - 步骤
- "Run it to make sure it fails" - 步骤
- "Implement the minimal code to make the test pass" - 步骤
- "Run the tests and make sure they pass" - 步骤
- "Commit" - 步骤

## Plan Document Header

**每个计划必须以以下头部开始：**

```markdown
# [Feature Name] Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about approach]

**Tech Stack:** [Key technologies/libraries]

---
```

## Task Structure

````markdown
### Task N: [Component Name]

**Files:**
- Create: `exact/path/to/file.py`
- Modify: `exact/path/to/existing.py:123-145`
- Test: `tests/exact/path/to/test.py`

- [ ] **Step 1: Write the failing test**

```python
def test_specific_behavior():
    result = function(input)
    assert result == expected
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pytest tests/path/test.py::test_name -v`
Expected: FAIL with "function not defined"

- [ ] **Step 3: Write minimal implementation**

```python
def function(input):
    return expected
```

- [ ] **Step 4: Run test to verify it passes**

Run: `pytest tests/path/test.py::test_name -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add tests/path/test.py src/path/file.py
git commit -m "feat: add specific feature"
```
````

## No Placeholders

每一步必须包含工程师实际需要的内容。以下属于**计划失败**——切勿编写：
- "TBD"、"TODO"、"implement later"、"fill in details"
- "Add appropriate error handling" / "add validation" / "handle edge cases"
- "Write tests for the above"（无实际测试代码）
- "Similar to Task N"（重复代码——工程师可能按乱序阅读任务）
- 只描述做什么而不展示如何做的步骤（代码步骤需要代码块）
- 引用任何任务中未定义的类型、函数或方法

## Remember
- 始终使用精确的文件路径
- 每一步包含完整代码——如果步骤修改代码，展示代码
- 精确的命令及预期输出
- 遵循 DRY、YAGNI、TDD 原则，频繁提交

## Self-Review

写完完整的计划后，以全新的视角审视 spec，对照 spec 检查计划。这是你自行执行的检查清单——而非子代理调度。

**1. Spec 覆盖：** 浏览 spec 中的每个部分/需求。能否指向实现它的任务？列出任何遗漏之处。

**2. 占位符扫描：** 搜索计划中的危险信号——上述"No Placeholders"部分中的任何模式。修复它们。

**3. 类型一致性：** 你在后续任务中使用的类型、方法签名和属性名称是否与先前任务中定义的一致？在 Task 3 中名为 `clearLayers()` 的函数但在 Task 7 中称为 `clearFullLayers()` 是一个 bug。

如果发现问题，直接修复。无需重新审查——只需修复并继续。如果发现 spec 需求没有对应任务，则添加该任务。

## Execution Handoff

保存计划后，提供执行选项：

**"Plan complete and saved to `docs/superpowers/plans/<filename>.md`. Two execution options:**

**1. Subagent-Driven (recommended)** - I dispatch a fresh subagent per task, review between tasks, fast iteration

**2. Inline Execution** - Execute tasks in this session using executing-plans, batch execution with checkpoints

**Which approach?"**

**如果选择 Subagent-Driven：**
- **必需的子技能：** 使用 superpowers:subagent-driven-development
- 每个任务使用新的子代理 + 两阶段审查

**如果选择 Inline Execution：**
- **必需的子技能：** 使用 superpowers:executing-plans
- 批量执行，带检查点以供审查
