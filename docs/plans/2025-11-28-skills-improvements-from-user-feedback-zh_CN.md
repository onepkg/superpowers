# 来自用户反馈的 Skills 改进方案

**日期：** 2025-11-28
**状态：** 草案
**来源：** 两个在真实开发场景中使用 superpowers 的 Claude 实例

---

## 执行摘要

两个 Claude 实例从实际开发会话中提供了详细的反馈。他们的反馈揭示了当前 skills 中存在的**系统性缺口**，这些缺口使得本可通过 skills 预防的 Bug 仍然被发布出去。

**关键见解：** 这些是问题报告，而不仅仅是解决方案建议。问题是真实存在的；解决方案需要仔细评估。

**核心主题：**
1. **验证缺口** - 我们验证操作是否成功，但没有验证它们是否达到了预期结果
2. **进程卫生** - 后台进程不断累积，在子 agent 之间相互干扰
3. **上下文优化** - 子 agent 接收到太多无关信息
4. **缺少自我反思** - 没有提示要求子 agent 在交接前对自己的工作进行批判性审视
5. **Mock 安全性** - Mock 可能在无检测的情况下偏离接口定义
6. **Skill 激活** - Skills 存在但未被读取/使用

---

## 已识别的问题

### 问题 1：配置变更验证缺口

**发生了什么：**
- 子 agent 测试了"OpenAI 集成"
- 设置了 `OPENAI_API_KEY` 环境变量
- 得到了状态码 200 的响应
- 报告"OpenAI 集成工作正常"
- **但是** 响应中包含 `"model": "claude-sonnet-4-20250514"` ——实际上使用的是 Anthropic

**根本原因：**
`verification-before-completion` 检查操作是否成功，但未检查结果是否反映了预期的配置变更。

**影响：** 高 —— 对集成测试产生虚假信心，Bug 被发布到生产环境

**典型失败模式：**
- 切换 LLM 提供商 → 验证状态码 200，但不检查模型名称
- 启用功能开关 → 验证没有错误，但不检查功能是否实际生效
- 变更环境 → 验证部署成功，但不检查环境变量

---

### 问题 2：后台进程累积

**发生了什么：**
- 在会话期间派发了多个子 agent
- 每个子 agent 都启动了后台服务器进程
- 进程不断累积（4 个以上服务器在运行）
- 旧进程仍然绑定着端口
- 后续 E2E 测试命中了配置错误的旧服务器
- 测试结果令人困惑/不正确

**根本原因：**
子 agent 是无状态的 —— 不知道之前子 agent 启动的进程。没有清理协议。

**影响：** 中高 —— 测试命中错误的服务器，出现误报/误负，调试混乱

---

### 问题 3：子 agent 提示中的上下文臃肿

**发生了什么：**
- 标准做法：让子 agent 读取完整的计划文件
- 实验：只给子 agent 任务 + 模式 + 文件 + 验证命令
- 结果：更快、更专注，一次性完成更常见

**根本原因：**
子 agent 在无关的计划章节上浪费 token 和注意力。

**影响：** 中等 —— 执行更慢，失败尝试更多

**有效做法：**
```
You are adding a single E2E test to packnplay's test suite.

**Your task:** Add `TestE2E_FeaturePrivilegedMode` to `pkg/runner/e2e_test.go`

**What to test:** A local devcontainer feature that requests `"privileged": true`
in its metadata should result in the container running with `--privileged` flag.

**Follow the exact pattern of TestE2E_FeatureOptionValidation** (at the end of the file)

**After writing, run:** `go test -v ./pkg/runner -run TestE2E_FeaturePrivilegedMode -timeout 5m`
```

---

### 问题 4：交接前缺乏自我反思

**发生了什么：**
- 增加了自我反思提示："用全新的眼光审视你的工作 —— 哪些地方可以做得更好？"
- 任务 5 的实施者通过自我反思发现测试失败是由实现 Bug 引起的，而不是测试 Bug
- 定位到第 99 行：`strings.Join(metadata.Entrypoint, " ")` 创建了非法的 Docker 语法
- 如果没有自我反思，实施者只会报告"测试失败"而不找出根本原因

**根本原因：**
实施者不会自然地退后一步，在报告完成前批判性地审视自己的作品。

**影响：** 中等 —— 实施者本可发现的 Bug 被交接给了审查者

---

### 问题 5：Mock 与接口的偏离

**发生了什么：**
```typescript
// 接口定义了 close()
interface PlatformAdapter {
  close(): Promise<void>;
}

// 代码（有 BUG）调用了 cleanup()
await adapter.cleanup();

// Mock（匹配了 BUG）定义了 cleanup()
vi.mock('web-adapter', () => ({
  WebAdapter: vi.fn().mockImplementation(() => ({
    cleanup: vi.fn().mockResolvedValue(undefined),  // 错误！
  })),
}));
```
- 测试通过了
- 运行时崩溃："adapter.cleanup is not a function"

**根本原因：**
Mock 是从有 Bug 的代码实际调用的方法推导出来的，而不是从接口定义推导的。TypeScript 无法捕获方法名错误的内联 mock。

**影响：** 高 —— 测试提供虚假信心，运行时崩溃

**为什么 testing-anti-patterns 没有阻止这个问题：**
该 skill 涵盖了测试 mock 行为和无理解情况下的 mock，但没有覆盖"从接口而非实现推导 mock"这一特定模式。

---

### 问题 6：代码审查者的文件访问

**发生了什么：**
- 派发了代码审查子 agent
- 无法找到测试文件："该文件在仓库中似乎不存在"
- 文件实际上存在
- 审查者不知道需要显式地先读取文件

**根本原因：**
审查者提示中没有包含明确指示读取文件的指令。

**影响：** 低中 —— 审查失败或不完整

---

### 问题 7：修复工作流的延迟

**发生了什么：**
- 实施者在自我反思中识别出 Bug
- 实施者知道如何修复
- 当前工作流：报告 → 我派发修复者 → 修复者修复 → 我验证
- 额外的往返增加了延迟，却没有增加价值

**根本原因：**
当实施者已经完成诊断后，实施者和修复者角色之间仍然存在僵化的分离。

**影响：** 低 —— 有延迟，但没有正确性问题

---

### 问题 8：Skills 未被读取

**发生了什么：**
- `testing-anti-patterns` skill 存在
- 人类和子 agent 在编写测试前都没有读取它
- 本可以预防一些问题（虽然不是全部 —— 见问题 5）

**根本原因：**
没有强制要求子 agent 读取相关 skill。没有提示中包含 skill 读取指令。

**影响：** 中等 —— 如果 skill 不被使用，投入就被浪费了

---

## 拟议改进

### 1. verification-before-completion：添加配置变更验证

**新增章节：**

```markdown
## Verifying Configuration Changes

When testing changes to configuration, providers, feature flags, or environment:

**Don't just verify the operation succeeded. Verify the output reflects the intended change.**

### Common Failure Pattern

Operation succeeds because *some* valid config exists, but it's not the config you intended to test.

### Examples

| Change | Insufficient | Required |
|--------|-------------|----------|
| Switch LLM provider | Status 200 | Response contains expected model name |
| Enable feature flag | No errors | Feature behavior actually active |
| Change environment | Deploy succeeds | Logs/vars reference new environment |
| Set credentials | Auth succeeds | Authenticated user/context is correct |

### Gate Function

```
BEFORE claiming configuration change works:

1. IDENTIFY: What should be DIFFERENT after this change?
2. LOCATE: Where is that difference observable?
   - Response field (model name, user ID)
   - Log line (environment, provider)
   - Behavior (feature active/inactive)
3. RUN: Command that shows the observable difference
4. VERIFY: Output contains expected difference
5. ONLY THEN: Claim configuration change works

Red flags:
  - "Request succeeded" without checking content
  - Checking status code but not response body
  - Verifying no errors but not positive confirmation
```

**为什么这样做有效：**
迫使验证的是**意图**，而不仅仅是操作是否成功。

---

### 2. subagent-driven-development：为 E2E 测试添加进程卫生

**新增章节：**

```markdown
## Process Hygiene for E2E Tests

When dispatching subagents that start services (servers, databases, message queues):

### Problem

Subagents are stateless - they don't know about processes started by previous subagents. Background processes persist and can interfere with later tests.

### Solution

**Before dispatching E2E test subagent, include cleanup in prompt:**

```
BEFORE starting any services:
1. Kill existing processes: pkill -f "<service-pattern>" 2>/dev/null || true
2. Wait for cleanup: sleep 1
3. Verify port free: lsof -i :<port> && echo "ERROR: Port still in use" || echo "Port free"

AFTER tests complete:
1. Kill the process you started
2. Verify cleanup: pgrep -f "<service-pattern>" || echo "Cleanup successful"
```

### Example

```
Task: Run E2E test of API server

Prompt includes:
"Before starting the server:
- Kill any existing servers: pkill -f 'node.*server.js' 2>/dev/null || true
- Verify port 3001 is free: lsof -i :3001 && exit 1 || echo 'Port available'

After tests:
- Kill the server you started
- Verify: pgrep -f 'node.*server.js' || echo 'Cleanup verified'"
```

### Why This Matters

- Stale processes serve requests with wrong config
- Port conflicts cause silent failures
- Process accumulation slows system
- Confusing test results (hitting wrong server)
```

**权衡分析：**
- 增加了提示中的模板代码
- 但能防止非常令人困惑的调试过程
- 对于 E2E 测试子 agent 来说值得

---

### 3. subagent-driven-development：添加精简上下文选项

**修改步骤 2：使用子 agent 执行任务**

**之前：**
```
Read that task carefully from [plan-file].
```

**之后：**
```
## Context Approaches

**Full Plan (default):**
Use when tasks are complex or have dependencies:
```
Read Task N from [plan-file] carefully.
```

**Lean Context (for independent tasks):**
Use when task is standalone and pattern-based:
```
You are implementing: [1-2 sentence task description]

File to modify: [exact path]
Pattern to follow: [reference to existing function/test]
What to implement: [specific requirement]
Verification: [exact command to run]

[Do NOT include full plan file]
```

**Use lean context when:**
- Task follows existing pattern (add similar test, implement similar feature)
- Task is self-contained (doesn't need context from other tasks)
- Pattern reference is sufficient (e.g., "follow TestE2E_FeatureOptionValidation")

**Use full plan when:**
- Task has dependencies on other tasks
- Requires understanding of overall architecture
- Complex logic that needs context
```

**示例：**
```
Lean context prompt:

"You are adding a test for privileged mode in devcontainer features.

File: pkg/runner/e2e_test.go
Pattern: Follow TestE2E_FeatureOptionValidation (at end of file)
Test: Feature with `"privileged": true` in metadata results in `--privileged` flag
Verify: go test -v ./pkg/runner -run TestE2E_FeaturePrivilegedMode -timeout 5m

Report: Implementation, test results, any issues."
```

**为什么这样做有效：**
减少 token 使用量，增强专注度，在适当情况下完成更快。

---

### 4. subagent-driven-development：添加自我反思步骤

**修改步骤 2：使用子 agent 执行任务**

**添加到提示模板中：**

```
When done, BEFORE reporting back:

Take a step back and review your work with fresh eyes.

Ask yourself:
- Does this actually solve the task as specified?
- Are there edge cases I didn't consider?
- Did I follow the pattern correctly?
- If tests are failing, what's the ROOT CAUSE (implementation bug vs test bug)?
- What could be better about this implementation?

If you identify issues during this reflection, fix them now.

Then report:
- What you implemented
- Self-reflection findings (if any)
- Test results
- Files changed
```

**为什么这样做有效：**
在交接前捕获实施者自己能发现的 Bug。已有案例记录：通过自我反思发现了 entrypoint Bug。

**权衡：**
每个任务增加约 30 秒，但能在审查前发现问题。

---

### 5. requesting-code-review：添加显式的文件读取指令

**修改 code-reviewer 模板：**

**在开头添加：**

```markdown
## Files to Review

BEFORE analyzing, read these files:

1. [List specific files that changed in the diff]
2. [Files referenced by changes but not modified]

Use Read tool to load each file.

If you cannot find a file:
- Check exact path from diff
- Try alternate locations
- Report: "Cannot locate [path] - please verify file exists"

DO NOT proceed with review until you've read the actual code.
```

**为什么这样做有效：**
明确的指令可以防止"找不到文件"的问题。

---

### 6. testing-anti-patterns：添加 Mock-接口偏离反模式

**新增反模式 6：**

```markdown
## Anti-Pattern 6: Mocks Derived from Implementation

**The violation:**
```typescript
// Code (BUGGY) calls cleanup()
await adapter.cleanup();

// Mock (MATCHES BUG) has cleanup()
const mock = {
  cleanup: vi.fn().mockResolvedValue(undefined)
};

// Interface (CORRECT) defines close()
interface PlatformAdapter {
  close(): Promise<void>;
}
```

**Why this is wrong:**
- Mock encodes the bug into the test
- TypeScript can't catch inline mocks with wrong method names
- Test passes because both code and mock are wrong
- Runtime crashes when real object is used

**The fix:**
```typescript
// ✅ GOOD: Derive mock from interface

// Step 1: Open interface definition (PlatformAdapter)
// Step 2: List methods defined there (close, initialize, etc.)
// Step 3: Mock EXACTLY those methods

const mock = {
  initialize: vi.fn().mockResolvedValue(undefined),
  close: vi.fn().mockResolvedValue(undefined),  // From interface!
};

// Now test FAILS because code calls cleanup() which doesn't exist
// That failure reveals the bug BEFORE runtime
```

### Gate Function

```
BEFORE writing any mock:

  1. STOP - Do NOT look at the code under test yet
  2. FIND: The interface/type definition for the dependency
  3. READ: The interface file
  4. LIST: Methods defined in the interface
  5. MOCK: ONLY those methods with EXACTLY those names
  6. DO NOT: Look at what your code calls

  IF your test fails because code calls something not in mock:
    ✅ GOOD - The test found a bug in your code
    Fix the code to call the correct interface method
    NOT the mock

  Red flags:
    - "I'll mock what the code calls"
    - Copying method names from implementation
    - Mock written without reading interface
    - "The test is failing so I'll add this method to the mock"
```

**Detection:**

When you see runtime error "X is not a function" and tests pass:
1. Check if X is mocked
2. Compare mock methods to interface methods
3. Look for method name mismatches
```

**为什么这样做有效：**
直接针对来自反馈的失败模式。

---

### 7. subagent-driven-development：要求测试子 agent 读取 Skills

**在涉及测试的任务提示模板中添加：**

```markdown
BEFORE writing any tests:

1. Read testing-anti-patterns skill:
   Use Skill tool: superpowers:testing-anti-patterns

2. Apply gate functions from that skill when:
   - Writing mocks
   - Adding methods to production classes
   - Mocking dependencies

This is NOT optional. Tests that violate anti-patterns will be rejected in review.
```

**为什么这样做有效：**
确保 skills 被实际使用，而不仅仅是存在。

**权衡：**
每个任务增加时间，但能防止整类 Bug。

---

### 8. subagent-driven-development：允许实施者修复自己发现的问题

**修改步骤 2：**

**当前：**
```
Subagent reports back with summary of work.
```

**拟议：**
```
Subagent performs self-reflection, then:

IF self-reflection identifies fixable issues:
  1. Fix the issues
  2. Re-run verification
  3. Report: "Initial implementation + self-reflection fix"

ELSE:
  Report: "Implementation complete"

Include in report:
- Self-reflection findings
- Whether fixes were applied
- Final verification results
```

**为什么这样做有效：**
当实施者已经知道如何修复时减少延迟。已有案例记录：对于 entrypoint Bug 本可节省一次往返通信。

**权衡：**
提示变得更复杂，但端到端速度更快。

---

## 实施计划

### 第一阶段：高影响力、低风险（优先执行）

1. **verification-before-completion：配置变更验证**
   - 明确的补充，不改变现有内容
   - 解决高影响力问题（测试中的虚假信心）
   - 文件：`skills/verification-before-completion/SKILL.md`

2. **testing-anti-patterns：Mock-接口偏离**
   - 新增反模式，不修改现有内容
   - 解决高影响力问题（运行时崩溃）
   - 文件：`skills/testing-anti-patterns/SKILL.md`

3. **requesting-code-review：显式文件读取**
   - 简单的模板添加
   - 修复具体问题（审查者找不到文件）
   - 文件：`skills/requesting-code-review/SKILL.md`

### 第二阶段：适度修改（谨慎测试）

4. **subagent-driven-development：进程卫生**
   - 新增章节，不改变工作流
   - 解决中高影响力问题（测试可靠性）
   - 文件：`skills/subagent-driven-development/SKILL.md`

5. **subagent-driven-development：自我反思**
   - 修改提示模板（风险较高）
   - 但已有实践证明能捕获 Bug
   - 文件：`skills/subagent-driven-development/SKILL.md`

6. **subagent-driven-development：Skills 读取要求**
   - 增加提示开销
   - 但确保 skills 被实际使用
   - 文件：`skills/subagent-driven-development/SKILL.md`

### 第三阶段：优化（先验证）

7. **subagent-driven-development：精简上下文选项**
   - 增加复杂性（两种方式）
   - 需要验证不会引起混淆
   - 文件：`skills/subagent-driven-development/SKILL.md`

8. **subagent-driven-development：允许实施者修复**
   - 改变工作流（风险较高）
   - 是优化，而非 Bug 修复
   - 文件：`skills/subagent-driven-development/SKILL.md`

---

## 未决问题

1. **精简上下文方案：**
   - 对于基于模式的任务，是否应该默认使用？
   - 如何决定使用哪种方案？
   - 过于精简而遗漏重要上下文的风险？

2. **自我反思：**
   - 是否会显著拖慢简单任务？
   - 是否只应用于复杂任务？
   - 如何防止"反思疲劳"，避免变成例行公事？

3. **进程卫生：**
   - 应该放在 subagent-driven-development 中还是一个独立的 skill 中？
   - 是否适用于 E2E 测试之外的其他工作流？
   - 如何处理进程应该持久存在的场景（如开发服务器）？

4. **Skills 读取强制：**
   - 是否应该要求所有子 agent 读取相关 skills？
   - 如何防止提示变得过长？
   - 过度文档化导致失去重点的风险？

---

## 成功指标

我们如何知道这些改进是有效的？

1. **配置验证：**
   - 零例"测试通过但使用了错误配置"
   - Jesse 不会说"这实际上并不是你以为的在测试什么"

2. **进程卫生：**
   - 零例"测试命中了错误的服务器"
   - E2E 测试运行中没有端口冲突错误

3. **Mock-接口偏离：**
   - 零例"测试通过但运行时因缺少方法而崩溃"
   - Mock 与接口之间没有方法名不匹配

4. **自我反思：**
   - 可衡量：实施者报告中是否包含自我反思发现？
   - 定性：更少的 Bug 进入代码审查？

5. **Skills 读取：**
   - 子 agent 报告引用 skill 的门控函数
   - 代码审查中违反反模式的情况减少

---

## 风险与缓解措施

### 风险：提示臃肿
**问题：** 添加所有这些要求会使提示变得过于庞大
**缓解措施：**
- 分阶段实施（不要一次性全部添加）
- 某些添加设置为条件性的（E2E 卫生仅用于 E2E 测试）
- 考虑为不同任务类型使用模板

### 风险：分析瘫痪
**问题：** 过多的反思/验证会拖慢执行速度
**缓解措施：**
- 保持门控函数快速（秒级，而非分钟级）
- 初始阶段精简上下文设为可选加入
- 监控任务完成时间

### 风险：虚假安全感
**问题：** 遵循清单并不能保证正确性
**缓解措施：**
- 强调门控函数是最低要求，而非最高标准
- 在 skills 中保留"运用判断力"的表述
- 记录说明 skills 捕获的是常见失败，而非所有失败

### 风险：Skill 分歧
**问题：** 不同 skill 给出冲突的建议
**缓解措施：**
- 审查所有 skills 的变更以确保一致性
- 记录 skills 之间的交互方式（集成章节）
- 在部署前使用真实场景进行测试

---

## 建议

**立即执行第一阶段：**
- verification-before-completion：配置变更验证
- testing-anti-patterns：Mock-接口偏离
- requesting-code-review：显式文件读取

**在最终确定前与 Jesse 一起测试第二阶段：**
- 获取关于自我反思影响的反馈
- 验证进程卫生方案
- 确认 skills 读取要求值得其开销

**第三阶段暂停，等待验证：**
- 精简上下文需要真实环境测试
- 实施者修复工作流的变更需要仔细评估

这些改进针对的是用户记录的、真实存在的问题，同时最小化了使 skills 变差的风险。
