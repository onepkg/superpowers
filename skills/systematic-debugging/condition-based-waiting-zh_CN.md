# 基于条件的等待

## 概述

脆弱的测试通常使用任意延迟来猜测时机。这会产生竞态条件，导致测试在快速机器上通过，但在负载下或 CI 中失败。

**核心原则：** 等待你实际关心的条件，而不是猜测需要多长时间。

## 何时使用

```dot
digraph when_to_use {
    "测试使用了 setTimeout/sleep？" [shape=diamond];
    "测试计时行为？" [shape=diamond];
    "记录为何需要超时" [shape=box];
    "使用基于条件的等待" [shape=box];

    "测试使用了 setTimeout/sleep？" -> "测试计时行为？" [label="是"];
    "测试计时行为？" -> "记录为何需要超时" [label="是"];
    "测试计时行为？" -> "使用基于条件的等待" [label="否"];
}
```

**在以下情况使用：**
- 测试包含任意延迟（`setTimeout`、`sleep`、`time.sleep()`）
- 测试是脆弱的（有时通过，在负载下失败）
- 测试在并行运行时超时
- 等待异步操作完成

**在以下情况不要使用：**
- 测试实际的计时行为（debounce、throttle 间隔）
- 如果使用任意超时，务必记录原因

## 核心模式

```typescript
// ❌ 之前：猜测时机
await new Promise(r => setTimeout(r, 50));
const result = getResult();
expect(result).toBeDefined();

// ✅ 之后：等待条件
await waitFor(() => getResult() !== undefined);
const result = getResult();
expect(result).toBeDefined();
```

## 快速模式

| 场景 | 模式 |
|----------|---------|
| 等待事件 | `waitFor(() => events.find(e => e.type === 'DONE'))` |
| 等待状态 | `waitFor(() => machine.state === 'ready')` |
| 等待计数 | `waitFor(() => items.length >= 5)` |
| 等待文件 | `waitFor(() => fs.existsSync(path))` |
| 复杂条件 | `waitFor(() => obj.ready && obj.value > 10)` |

## 实现

通用轮询函数：
```typescript
async function waitFor<T>(
  condition: () => T | undefined | null | false,
  description: string,
  timeoutMs = 5000
): Promise<T> {
  const startTime = Date.now();

  while (true) {
    const result = condition();
    if (result) return result;

    if (Date.now() - startTime > timeoutMs) {
      throw new Error(`Timeout waiting for ${description} after ${timeoutMs}ms`);
    }

    await new Promise(r => setTimeout(r, 10)); // 每 10ms 轮询一次
  }
}
```

参见同一目录下的 `condition-based-waiting-example.ts`，该文件包含来自实际调试会话的完整实现，以及特定领域的辅助函数（`waitForEvent`、`waitForEventCount`、`waitForEventMatch`）。

## 常见错误

**❌ 轮询过快：** `setTimeout(check, 1)` - 浪费 CPU
**✅ 修复：** 每 10ms 轮询一次

**❌ 没有超时：** 如果条件永远不满足则无限循环
**✅ 修复：** 始终包含带有清晰错误信息的超时

**❌ 数据过期：** 在循环前缓存状态
**✅ 修复：** 在循环内部调用 getter 以获取最新数据

## 何时任意超时是正确的

```typescript
// 工具每 100ms 触发一次 - 需要 2 个 tick 来验证部分输出
await waitForEvent(manager, 'TOOL_STARTED'); // 首先：等待条件
await new Promise(r => setTimeout(r, 200));   // 然后：等待计时行为
// 200ms = 在 100ms 间隔下的 2 个 tick - 已记录并说明理由
```

**要求：**
1. 首先等待触发条件
2. 基于已知的计时（而非猜测）
3. 注释解释原因

## 实际影响

来自调试会话（2025-10-03）：
- 修复了 3 个文件中的 15 个脆弱测试
- 通过率：60% → 100%
- 执行时间：快了 40%
- 不再有竞态条件
