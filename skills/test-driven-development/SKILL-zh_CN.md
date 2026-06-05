---
name: test-driven-development
description: Use when implementing any feature or bugfix, before writing implementation code
---

# 测试驱动开发 (TDD)

## 概述

先编写测试。观察其失败。编写最简代码使其通过。

**核心原则：** 如果你没有观察过测试失败，你就无法确定它是否测试了正确的东西。

**违反规则的文字表述就是违反规则的精神。**

## 何时使用

**始终使用：**
- 新功能
- Bug 修复
- 重构
- 行为变更

**例外情况（需征求你的 human partner 意见）：**
- 一次性原型
- 生成代码
- 配置文件

在想"就这一次不写 TDD"？停下。这是在合理化。

## 铁律

```
没有失败的测试，就不写生产代码
```

先写了代码？删掉。重新开始。

**没有例外：**
- 不要保留作为"参考"
- 不要在写测试时"适配"它
- 不要去看它
- 删除就是删除

从测试开始全新实现。没有商量余地。

## 红-绿-重构

```dot
digraph tdd_cycle {
    rankdir=LR;
    red [label="RED\n编写失败测试", shape=box, style=filled, fillcolor="#ffcccc"];
    verify_red [label="验证失败\n是否正确", shape=diamond];
    green [label="GREEN\n最简代码", shape=box, style=filled, fillcolor="#ccffcc"];
    verify_green [label="验证通过\n全部绿色", shape=diamond];
    refactor [label="REFACTOR\n清理代码", shape=box, style=filled, fillcolor="#ccccff"];
    next [label="下一步", shape=ellipse];

    red -> verify_red;
    verify_red -> green [label="是"];
    verify_red -> red [label="失败\n不正确"];
    green -> verify_green;
    verify_green -> refactor [label="是"];
    verify_green -> green [label="否"];
    refactor -> verify_green [label="保持\n绿色"];
    verify_green -> next;
    next -> red;
}
```

### RED - 编写失败测试

编写一个最简测试，展示应该发生什么。

<Good>
```typescript
test('重试失败操作3次', async () => {
  let attempts = 0;
  const operation = () => {
    attempts++;
    if (attempts < 3) throw new Error('fail');
    return 'success';
  };

  const result = await retryOperation(operation);

  expect(result).toBe('success');
  expect(attempts).toBe(3);
});
```
清晰的命名，测试真实行为，只测一件事
</Good>

<Bad>
```typescript
test('重试正常工作', async () => {
  const mock = jest.fn()
    .mockRejectedValueOnce(new Error())
    .mockRejectedValueOnce(new Error())
    .mockResolvedValueOnce('success');
  await retryOperation(mock);
  expect(mock).toHaveBeenCalledTimes(3);
});
```
命名模糊，测试的是 mock 而非代码
</Bad>

**要求：**
- 一个行为
- 清晰的命名
- 真实代码（除非不可避免，否则不使用 mock）

### 验证 RED - 观察其失败

**必须执行。绝不能跳过。**

```bash
npm test path/to/test.test.ts
```

确认：
- 测试失败（而非报错）
- 失败信息符合预期
- 因功能缺失而失败（而非拼写错误）

**测试通过了？** 你在测试已有行为。修正测试。

**测试报错了？** 修正错误，重新运行直到正确失败。

### GREEN - 最简代码

编写能通过测试的最简单代码。

<Good>
```typescript
async function retryOperation<T>(fn: () => Promise<T>): Promise<T> {
  for (let i = 0; i < 3; i++) {
    try {
      return await fn();
    } catch (e) {
      if (i === 2) throw e;
    }
  }
  throw new Error('unreachable');
}
```
刚好够通过测试
</Good>

<Bad>
```typescript
async function retryOperation<T>(
  fn: () => Promise<T>,
  options?: {
    maxRetries?: number;
    backoff?: 'linear' | 'exponential';
    onRetry?: (attempt: number) => void;
  }
): Promise<T> {
  // YAGNI
}
```
过度设计
</Bad>

不要添加超出测试范围的功能、重构其他代码或进行"改进"。

### 验证 GREEN - 观察其通过

**必须执行。**

```bash
npm test path/to/test.test.ts
```

确认：
- 测试通过
- 其他测试仍然通过
- 输出干净（无错误、无警告）

**测试失败了？** 修正代码，而非测试。

**其他测试失败了？** 立即修正。

### REFACTOR - 清理代码

仅在通过绿色阶段后：
- 消除重复
- 改善命名
- 提取辅助函数

保持测试为绿色。不要增加行为。

### 重复

下一个功能的失败测试。

## 良好测试的标准

| 品质 | 好的 | 差的 |
|---------|------|-----|
| **最简** | 一件事。命名中有"和"字？拆开。 | `test('验证邮箱和域名和空格')` |
| **清晰** | 命名描述行为 | `test('test1')` |
| **展示意图** | 展示期望的 API | 模糊了代码应该做什么 |

## 为什么顺序很重要

**"我会在之后写测试来验证它是否工作"**

事后编写的测试会立即通过。立即通过证明不了什么：
- 可能测试了错误的东西
- 可能测试了实现而非行为
- 可能遗漏了你忘记的边缘情况
- 你从未见过它捕捉到 bug

测试优先迫使你亲眼看到测试失败，证明它确实在测试某些东西。

**"我已经手动测试了所有边缘情况"**

手动测试是临时的。你以为自己测试了全部，但：
- 没有测试记录
- 代码变更后无法重新运行
- 压力下容易遗漏情况
- "我试的时候能跑"不等于全面覆盖

自动化测试是系统性的。它们每次以相同的方式运行。

**"删除X小时的工作是浪费"**

沉没成本谬误。时间已经花掉了。你现在面临选择：
- 删除并用 TDD 重写（再花X小时，高置信度）
- 保留并事后补充测试（30分钟，低置信度，很可能有 bug）

真正的"浪费"是保留你无法信任的代码。没有真实测试的工作代码就是技术债。

**"TDD 太教条，务实就是要灵活变通"**

TDD 本身就是务实的：
- 在提交前发现 bug（比事后调试更快）
- 防止回归（测试立即捕获破坏）
- 记录行为（测试展示如何使用代码）
- 支持重构（自由修改，测试捕获破坏）

"务实"的捷径 = 在生产环境调试 = 更慢。

**"事后测试能达到同样的目标——关键是精神而非形式"**

不。事后测试回答的是"这段代码做了什么？"测试优先回答的是"这段代码应该做什么？"

事后测试受你的实现偏见影响。你测试的是你构建的东西，而非真正需要的东西。你验证的是你记得的边缘情况，而非你发现的边缘情况。

测试优先迫使你在实现之前发现边缘情况。事后测试验证你是否记得所有情况（你并没有）。

事后花30分钟补测试 ≠ TDD。你得到了覆盖率，但失去了测试有效的证明。

## 常见的合理化借口

| 借口 | 现实 |
|--------|---------|
| "太简单了没必要测试" | 简单代码也会出问题。测试只需30秒。 |
| "我之后会补测试" | 立即通过的测试证明不了什么。 |
| "事后测试能达到同样目标" | 事后测试 = "这段代码做了什么？" 测试优先 = "这段代码应该做什么？" |
| "已经手动测试过了" | 临时测试 ≠ 系统性测试。没有记录，无法重新运行。 |
| "删除X小时是浪费" | 沉没成本谬误。保留未验证的代码就是技术债。 |
| "保留作为参考，先写测试" | 你会去适配它。那还是事后测试。删除就是删除。 |
| "需要先探索一下" | 可以。扔掉探索结果，从 TDD 开始。 |
| "测试难写 = 设计不清晰" | 倾听测试。难测试 = 难使用。 |
| "TDD 会拖慢我" | TDD 比调试更快。务实 = 测试优先。 |
| "手动测试更快" | 手动测试无法证明边缘情况。每次变更都得重新测试。 |
| "现有代码没有测试" | 你正在改进它。为现有代码添加测试。 |

## 红旗警告 - 停下并重新开始

- 先写代码后写测试
- 实现后再写测试
- 测试立即通过
- 无法解释测试为什么失败
- 测试"之后"再添加
- 合理化"就这一次"
- "我已经手动测试过了"
- "事后测试能达到同样的目的"
- "关键是精神而非形式"
- "保留作为参考"或"适配现有代码"
- "已经花了X小时，删除是浪费"
- "TDD 太教条，我要务实"
- "这个不一样因为……"

**以上所有情况都意味着：删除代码。用 TDD 重新开始。**

## 示例：Bug 修复

**Bug：** 空邮箱被接受

**RED**
```typescript
test('拒绝空邮箱', async () => {
  const result = await submitForm({ email: '' });
  expect(result.error).toBe('Email required');
});
```

**验证 RED**
```bash
$ npm test
FAIL: expected 'Email required', got undefined
```

**GREEN**
```typescript
function submitForm(data: FormData) {
  if (!data.email?.trim()) {
    return { error: 'Email required' };
  }
  // ...
}
```

**验证 GREEN**
```bash
$ npm test
PASS
```

**REFACTOR**
如果需要，提取验证逻辑以支持多个字段。

## 验证清单

在标记工作完成前：

- [ ] 每个新函数/方法都有测试
- [ ] 实现前观察了每个测试失败
- [ ] 每个测试因预期原因失败（功能缺失，而非拼写错误）
- [ ] 编写了最简代码以通过每个测试
- [ ] 所有测试通过
- [ ] 输出干净（无错误、无警告）
- [ ] 测试使用真实代码（仅当不可避免时使用 mock）
- [ ] 覆盖了边缘情况和错误

不能勾选全部？你跳过了 TDD。重新开始。

## 遇到困难时

| 问题 | 解决方案 |
|---------|----------|
| 不知道如何测试 | 编写期望的 API。先写断言。询问你的 human partner。 |
| 测试太复杂 | 设计太复杂。简化接口。 |
| 必须 mock 所有东西 | 代码耦合度过高。使用依赖注入。 |
| 测试设置过于庞大 | 提取辅助函数。仍然复杂？简化设计。 |

## 调试集成

发现 bug？编写一个能复现它的失败测试。遵循 TDD 周期。测试同时证明了修复并防止回归。

永远不要在无测试的情况下修复 bug。

## 测试反模式

在添加 mock 或测试工具时，阅读 @testing-anti-patterns.md 以避免常见陷阱：
- 测试 mock 行为而非真实行为
- 为测试向生产类添加专有方法
- 在不理解依赖关系的情况下使用 mock

## 最终规则

```
生产代码 → 存在测试且测试首先失败
否则 → 不是 TDD
```

未经你的 human partner 允许，没有例外。
