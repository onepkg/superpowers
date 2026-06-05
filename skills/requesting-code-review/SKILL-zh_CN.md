---
name: requesting-code-review
description: Use when completing tasks, implementing major features, or before merging to verify work meets requirements
---

# 请求代码审查

派遣代码审查子代理，在问题级联之前发现它们。审查者获得精心构建的评估上下文——而不是你会话的历史记录。这使审查者专注于工作成果本身，而非你的思考过程，同时也为你保留继续工作的上下文。

**核心原则：** 尽早审查，经常审查。

## 何时请求审查

**必选时机：**
- 在子代理驱动的开发中，每个任务完成后
- 完成主要功能后
- 合并到主分支前

**可选但有价值的时机：**
- 遇到困难时（获取新视角）
- 重构前（基线检查）
- 修复复杂 bug 后

## 如何请求

**1. 获取 git SHAs：**
```bash
BASE_SHA=$(git rev-parse HEAD~1)  # or origin/main
HEAD_SHA=$(git rev-parse HEAD)
```

**2. 派遣代码审查子代理：**

使用 Task 工具，类型为 `general-purpose`，填写 `code-reviewer.md` 模板

**占位符：**
- `{DESCRIPTION}` - 你所构建内容的简要总结
- `{PLAN_OR_REQUIREMENTS}` - 它应该实现的功能
- `{BASE_SHA}` - 起始提交
- `{HEAD_SHA}` - 结束提交

**3. 根据反馈行动：**
- 立即修复 Critical 问题
- 在继续之前修复 Important 问题
- 记录 Minor 问题稍后处理
- 如果审查者判断有误，提出异议（附上理由）

## 示例

```
[Just completed Task 2: Add verification function]

You: Let me request code review before proceeding.

BASE_SHA=$(git log --oneline | grep "Task 1" | head -1 | awk '{print $1}')
HEAD_SHA=$(git rev-parse HEAD)

[Dispatch code reviewer subagent]
  DESCRIPTION: Added verifyIndex() and repairIndex() with 4 issue types
  PLAN_OR_REQUIREMENTS: Task 2 from docs/superpowers/plans/deployment-plan.md
  BASE_SHA: a7981ec
  HEAD_SHA: 3df7661

[Subagent returns]:
  Strengths: Clean architecture, real tests
  Issues:
    Important: Missing progress indicators
    Minor: Magic number (100) for reporting interval
  Assessment: Ready to proceed

You: [Fix progress indicators]
[Continue to Task 3]
```

## 与工作流集成

**子代理驱动开发：**
- 每个任务后都进行审查
- 在问题叠加前发现它们
- 修复后再进入下一个任务

**执行计划：**
- 每个任务后或在自然检查点进行审查
- 获取反馈，应用，继续

**临时开发：**
- 合并前进行审查
- 遇到困难时进行审查

## 红旗警示

**绝对不要：**
- 因为"这很简单"而跳过审查
- 忽略 Critical 问题
- 带着未修复的 Important 问题继续推进
- 与合理的 technical 反馈争论

**如果审查者判断有误：**
- 用技术理由提出异议
- 展示证明其工作的代码/测试
- 请求澄清

参见模板：requesting-code-review/code-reviewer.md
