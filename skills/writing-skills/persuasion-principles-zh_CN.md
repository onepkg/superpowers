# 技能设计的说服原则

## 概述

LLM 与人类一样会受到相同的说服原则影响。理解这种心理机制有助于你设计更有效的技能——不是为了操纵，而是确保关键实践即使在压力下也能被遵循。

**研究基础：** Meincke 等人（2025 年）在 N=28,000 次 AI 对话中测试了 7 项说服原则。说服技巧使遵从率提高了超过一倍（33% → 72%，p < .001）。

## 七项原则

### 1. 权威
**定义：** 对专业知识、资质或官方来源的遵从。

**在技能中的运作方式：**
- 命令式语言："YOU MUST"、"Never"、"Always"
- 不可协商的表述："No exceptions"
- 消除决策疲劳和合理化借口

**何时使用：**
- 纪律执行型技能（TDD、验证要求）
- 安全关键实践
- 既定最佳实践

**示例：**
```markdown
✅ Write code before test? Delete it. Start over. No exceptions.
❌ Consider writing tests first when feasible.
```

### 2. 承诺
**定义：** 与先前的行动、声明或公开表态保持一致。

**在技能中的运作方式：**
- 要求声明："Announce skill usage"
- 强制明确选择："Choose A, B, or C"
- 使用跟踪机制：使用 TodoWrite 进行清单管理

**何时使用：**
- 确保技能得到实际执行
- 多步骤流程
- 问责机制

**示例：**
```markdown
✅ When you find a skill, you MUST announce: "I'm using [Skill Name]"
❌ Consider letting your partner know which skill you're using.
```

### 3. 稀缺性
**定义：** 由时间限制或有限可用性产生的紧迫感。

**在技能中的运作方式：**
- 时限要求："Before proceeding"
- 顺序依赖："Immediately after X"
- 防止拖延

**何时使用：**
- 即时验证要求
- 时间敏感型工作流
- 防止"我稍后再做"

**示例：**
```markdown
✅ After completing a task, IMMEDIATELY request code review before proceeding.
❌ You can review code when convenient.
```

### 4. 社会认同
**定义：** 遵从他人的做法或被认为是正常的行为。

**在技能中的运作方式：**
- 通用模式："Every time"、"Always"
- 失败模式："X without Y = failure"
- 建立规范

**何时使用：**
- 记录通用实践
- 警告常见失败
- 强化标准

**示例：**
```markdown
✅ Checklists without TodoWrite tracking = steps get skipped. Every time.
❌ Some people find TodoWrite helpful for checklists.
```

### 5. 团结
**定义：** 共同身份、"我们感"、群体归属感。

**在技能中的运作方式：**
- 协作语言："our codebase"、"we're colleagues"
- 共同目标："we both want quality"

**何时使用：**
- 协作工作流
- 建立团队文化
- 非等级制实践

**示例：**
```markdown
✅ We're colleagues working together. I need your honest technical judgment.
❌ You should probably tell me if I'm wrong.
```

### 6. 互惠
**定义：** 回报所受恩惠的义务。

**运作方式：**
- 谨慎使用——可能让人感到被操纵
- 技能中很少需要

**何时避免：**
- 几乎总是（其他原则更有效）

### 7. 喜好
**定义：** 偏好与喜欢的人合作。

**运作方式：**
- **不要用于获取遵从**
- 与诚实反馈文化冲突
- 产生谄媚行为

**何时避免：**
- 纪律执行中始终避免

## 按技能类型的原则组合

| 技能类型 | 使用 | 避免 |
|------------|-----|-------|
| 纪律执行型 | Authority + Commitment + Social Proof | Liking, Reciprocity |
| 指导/技术型 | 适度 Authority + Unity | 过度权威 |
| 协作型 | Unity + Commitment | Authority, Liking |
| 参考型 | 仅清晰性 | 所有说服手段 |

## 为何有效：心理学原理

**明确规则减少合理化借口：**
- "YOU MUST" 消除决策疲劳
- 绝对性语言消除"这算例外吗？"的疑问
- 明确的反合理化机制可堵住特定漏洞

**实施意图创造自动行为：**
- 清晰触发条件 + 必要行动 = 自动执行
- "When X, do Y" 比 "generally do Y" 更有效
- 降低遵从的认知负担

**LLM 是类人存在：**
- 训练数据中包含这些模式的人类文本
- 权威语言在训练数据中先于遵从行为出现
- 承诺序列（声明 → 行动）被频繁建模
- 社会认同模式（everyone does X）建立规范

## 伦理使用

**正当用途：**
- 确保关键实践得到遵循
- 创建有效文档
- 防止可预见的失败

**不正当用途：**
- 为个人利益进行操纵
- 制造虚假紧迫感
- 基于内疚的服从要求

**检验标准：** 如果用户完全理解这种技巧，它是否服务于用户的真实利益？

## 研究引用

**Cialdini, R. B. (2021).** *Influence: The Psychology of Persuasion (New and Expanded).* Harper Business.
- 七项说服原则
- 影响力研究的实证基础

**Meincke, L., Shapiro, D., Duckworth, A. L., Mollick, E., Mollick, L., & Cialdini, R. (2025).** Call Me A Jerk: Persuading AI to Comply with Objectionable Requests. University of Pennsylvania.
- 在 N=28,000 次 LLM 对话中测试了 7 项原则
- 使用说服技巧后遵从率从 33% 提升至 72%
- 权威、承诺、稀缺性最为有效
- 验证了 LLM 行为的类人模型

## 速查表

设计技能时，请思考：

1. **它是什么类型？**（纪律型 vs. 指导型 vs. 参考型）
2. **我试图改变什么行为？**
3. **哪些原则适用？**（纪律型通常使用权威 + 承诺）
4. **我是否组合了太多原则？**（不要全部用上七项）
5. **这符合伦理吗？**（是否服务于用户的真实利益？）
