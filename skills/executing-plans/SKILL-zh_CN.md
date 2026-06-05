---
name: executing-plans
description: Use when you have a written implementation plan to execute in a separate session with review checkpoints
---

# 执行计划

## 概述

加载计划，批判性审查，执行所有任务，完成后报告。

**开始时声明：** "我正在使用 executing-plans skill 来执行此计划。"

**注意：** 告诉你的合作伙伴，Superpowers 在支持子代理的环境下效果更好。如果在支持子代理的平台（如 Claude Code 或 Codex）上运行，其工作质量将显著提高。如果子代理可用，请使用 superpowers:subagent-driven-development 替代本 skill。

## 流程

### 第 1 步：加载并审查计划
1. 读取计划文件
2. 批判性审查——识别对计划存在的任何疑问或担忧
3. 如有疑问：在开始前向你的合作伙伴提出
4. 如无疑问：创建 TodoWrite 并继续

### 第 2 步：执行任务

对每个任务：
1. 标记为 in_progress
2. 精确遵循每一步（计划已拆分为小步骤）
3. 按指定要求运行验证
4. 标记为 completed

### 第 3 步：完成开发

在所有任务完成并验证后：
- 声明："我正在使用 finishing-a-development-branch skill 来完成这项工作。"
- **必需的子 skill：** 使用 superpowers:finishing-a-development-branch
- 按照该 skill 验证测试、展示选项、执行选择

## 何时停止并寻求帮助

**在以下情况立即停止执行：**
- 遇到阻塞（缺少依赖、测试失败、指令不清晰）
- 计划存在严重缺陷导致无法开始
- 不理解某条指令
- 验证反复失败

**主动寻求澄清，不要猜测。**

## 何时重新审视前面的步骤

**在以下情况返回审查（第 1 步）：**
- 合作伙伴根据你的反馈更新了计划
- 需要重新思考基本方案

**不要强行突破阻塞点——停下来询问。**

## 记住
- 首先批判性审查计划
- 精确遵循计划步骤
- 不要跳过验证
- 按计划引用相关 skills
- 遇到阻塞时停下来，不要猜测
- 未经用户明确同意，切勿在 main/master 分支上开始实现

## 集成

**必需的工作流 skills：**
- **superpowers:using-git-worktrees** - 确保隔离的工作空间（创建工作空间或验证已有工作空间）
- **superpowers:writing-plans** - 创建本 skill 要执行的计划
- **superpowers:finishing-a-development-branch** - 在所有任务完成后完成开发
