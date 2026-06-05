# 文档审查系统设计

## 概述

在 superpowers 工作流中新增两个审查阶段：

1. **Spec 文档审查** - brainstorming 之后，writing-plans 之前
2. **Plan 文档审查** - writing-plans 之后，实施之前

两者均遵循与实施审查相同的迭代循环模式。

## Spec 文档审查器

**目的：** 验证 spec 是否完整、一致，并准备好进入实施规划阶段。

**位置：** `skills/brainstorming/spec-document-reviewer-prompt.md`

**检查内容：**

| 类别 | 检查项目 |
|------|----------|
| 完整性 | TODOs、占位符、"TBD"、不完整的章节 |
| 覆盖范围 | 缺失的错误处理、边缘情况、集成点 |
| 一致性 | 内部矛盾、冲突的需求 |
| 清晰度 | 模糊的需求 |
| YAGNI | 未经请求的功能、过度设计 |

**输出格式：**
```
## Spec Review

**状态：** 已批准 | 发现问题

**问题（如有）：**
- [章节 X]：[问题] - [为什么重要]

**建议（非强制）：**
- [不妨碍批准的改进建议]
```

**审查循环：** 发现问题 -> brainstorming 代理修复 -> 重新审查 -> 重复直至批准。

**调度机制：** 使用 Task 工具，`subagent_type: general-purpose`。审查器 prompt 模板提供完整 prompt。brainstorming skill 的控制器负责调度审查器。

## Plan 文档审查器

**目的：** 验证 plan 是否完整、与 spec 匹配，并且具有合理的任务分解。

**位置：** `skills/writing-plans/plan-document-reviewer-prompt.md`

**检查内容：**

| 类别 | 检查项目 |
|------|----------|
| 完整性 | TODOs、占位符、不完整的任务 |
| Spec 一致性 | Plan 覆盖了 spec 需求，无范围蔓延 |
| 任务分解 | 任务原子化、边界清晰 |
| 任务语法 | 任务和步骤使用复选框语法 |
| Chunk 大小 | 每个 chunk 不超过 1000 行 |

**Chunk 定义：** chunk 是 plan 文档内任务的逻辑分组，以 `## Chunk N: <名称>` 标题分隔。writing-plans skill 根据逻辑阶段（如"基础"、"核心功能"、"集成"）创建这些边界。每个 chunk 应足够独立，以便单独审查。

**Spec 一致性验证：** 审查器接收以下两者：
1. plan 文档（或当前 chunk）
2. spec 文档的路径作为参考

审查器阅读两者并比较需求覆盖情况。

**输出格式：** 与 spec 审查器相同，但限定在当前 chunk 范围内。

**审查流程（逐 chunk）：**
1. writing-plans 创建 chunk N
2. 控制器调度 plan-document-reviewer，附带 chunk N 内容和 spec 路径
3. 审查器读取 chunk 和 spec，返回结论
4. 如果发现问题：writing-plans 代理修复 chunk N，跳转至步骤 2
5. 如果批准：继续处理 chunk N+1
6. 重复直至所有 chunk 均获批准

**调度机制：** 与 spec 审查器相同 - 使用 Task 工具，`subagent_type: general-purpose`。

## 更新后的工作流

```
brainstorming -> spec -> SPEC 审查循环 -> writing-plans -> plan -> PLAN 审查循环 -> 实施
```

**Spec 审查循环：**
1. Spec 完成
2. 调度审查器
3. 如果发现问题：修复 -> 跳转至步骤 2
4. 如果批准：继续

**Plan 审查循环：**
1. Chunk N 完成
2. 调度审查器审查 chunk N
3. 如果发现问题：修复 -> 跳转至步骤 2
4. 如果批准：下一个 chunk 或进入实施

## Markdown 任务语法

任务和步骤使用复选框语法：

```markdown
- [ ] ### Task 1: 名称

- [ ] **Step 1：** 描述
  - 文件：path
  - 命令：cmd
```

## 错误处理

**审查循环终止：**
- 无硬性迭代限制 - 循环持续直至审查器批准
- 如果循环超过 5 次迭代，控制器应将此情况上报给人类以获取指导
- 人类可选择：继续迭代、在已知问题下批准、或中止

**分歧处理：**
- 审查器为咨询性质 - 它们标记问题但不阻止进行
- 如果代理认为审查反馈不正确，应在修复中说明原因
- 如果对同一问题经过 3 次迭代后分歧仍然存在，上报给人类

**审查器输出格式异常：**
- 控制器应验证审查器输出包含必要字段（状态、问题（如适用））
- 如果格式异常，重新调度审查器并附上期望格式说明
- 连续 2 次格式异常响应后，上报给人类

## 需要更改的文件

**新增文件：**
- `skills/brainstorming/spec-document-reviewer-prompt.md`
- `skills/writing-plans/plan-document-reviewer-prompt.md`

**修改的文件：**
- `skills/brainstorming/SKILL.md` - 在 spec 编写后添加审查循环
- `skills/writing-plans/SKILL.md` - 添加逐 chunk 审查循环，更新任务语法示例
