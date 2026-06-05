# 测试反模式

**在以下情况参考本文档：** 编写或修改测试时，添加 mock 时，或者想要在生产代码中添加仅测试使用的方法时。

## 概述

测试必须验证真实行为，而不是 mock 行为。Mock 是一种隔离手段，而不是被测试的对象。

**核心原则：** 测试代码的功能，而不是 mock 的功能。

**遵循严格的 TDD 可以防止这些反模式。**

## 铁律

```
1. 绝不测试 mock 行为
2. 绝不向生产类添加仅测试使用的方法
3. 在不理解依赖关系之前绝不使用 mock
```

## 反模式 1：测试 Mock 行为

**错误示例：**
```typescript
// ❌ 错误：测试 mock 是否存在
test('renders sidebar', () => {
  render(<Page />);
  expect(screen.getByTestId('sidebar-mock')).toBeInTheDocument();
});
```

**为什么这是错的：**
- 你验证的是 mock 能工作，而不是组件能工作
- 测试在 mock 存在时通过，不存在时失败
- 对真实行为毫无说明

**你的人类搭档的纠正：** "我们是在测试一个 mock 的行为吗？"

**正确做法：**
```typescript
// ✅ 正确：测试真实组件或不使用 mock
test('renders sidebar', () => {
  render(<Page />);  // 不要 mock sidebar
  expect(screen.getByRole('navigation')).toBeInTheDocument();
});

// 或者如果为了隔离而必须 mock sidebar：
// 不要断言 mock —— 测试 Page 在有 sidebar 时的行为
```

### 关卡检查

```
在对任何 mock 元素进行断言之前：
  问自己："我是在测试真实组件行为，还是在测试 mock 是否存在？"

  如果是在测试 mock 是否存在：
    停止 —— 删除该断言或取消对组件的 mock

  改为测试真实行为
```

## 反模式 2：在生产代码中添加仅测试使用的方法

**错误示例：**
```typescript
// ❌ 错误：destroy() 只在测试中使用
class Session {
  async destroy() {  // 看起来像生产 API！
    await this._workspaceManager?.destroyWorkspace(this.id);
    // ... 清理
  }
}

// 在测试中
afterEach(() => session.destroy());
```

**为什么这是错的：**
- 生产类被仅测试使用的代码污染
- 如果在生产环境中被意外调用，后果危险
- 违反 YAGNI 和关注点分离原则
- 混淆了对象生命周期与实体生命周期

**正确做法：**
```typescript
// ✅ 正确：测试工具处理测试清理
// Session 没有 destroy() —— 它在生产环境中是无状态的

// 在 test-utils/ 中
export async function cleanupSession(session: Session) {
  const workspace = session.getWorkspaceInfo();
  if (workspace) {
    await workspaceManager.destroyWorkspace(workspace.id);
  }
}

// 在测试中
afterEach(() => cleanupSession(session));
```

### 关卡检查

```
在向生产类添加任何方法之前：
  问自己："这个方法只在测试中使用吗？"

  如果是：
    停止 —— 不要添加它
    改为将其放在测试工具中

  问自己："这个类拥有该资源的生命周期吗？"

  如果不是：
    停止 —— 这个类不适合此方法
```

## 反模式 3：在不理解的情况下使用 Mock

**错误示例：**
```typescript
// ❌ 错误：Mock 破坏了测试逻辑
test('detects duplicate server', () => {
  // Mock 阻止了测试所依赖的配置写入！
  vi.mock('ToolCatalog', () => ({
    discoverAndCacheTools: vi.fn().mockResolvedValue(undefined)
  }));

  await addServer(config);
  await addServer(config);  // 应该抛出异常 —— 但不会！
});
```

**为什么这是错的：**
- 被 mock 的方法具有测试所依赖的副作用（写入配置）
- 过度 mock 以"确保安全"反而破坏了实际行为
- 测试因错误原因通过或以神秘方式失败

**正确做法：**
```typescript
// ✅ 正确：在正确的层级使用 mock
test('detects duplicate server', () => {
  // mock 慢的部分，保留测试需要的行为
  vi.mock('MCPServerManager'); // 只 mock 慢的服务器启动

  await addServer(config);  // 配置已写入
  await addServer(config);  // 检测到重复 ✓
});
```

### 关卡检查

```
在对任何方法使用 mock 之前：
  停止 —— 先不要 mock

  1. 问自己："真实方法有什么副作用？"
  2. 问自己："这个测试依赖于其中哪些副作用？"
  3. 问自己："我完全理解这个测试需要什么吗？"

  如果依赖于副作用：
    在更低层级使用 mock（实际的慢速/外部操作）
    或者使用保留必要行为的测试替身
    而不是测试所依赖的高层级方法

  如果不确定测试依赖什么：
    先用真实实现运行测试
    观察实际需要发生什么
    然后在正确层级添加最小化的 mock

  危险信号：
    - "我 mock 这个是为了安全起见"
    - "这个可能很慢，最好 mock 掉"
    - 不理解依赖链就使用 mock
```

## 反模式 4：不完整的 Mock

**错误示例：**
```typescript
// ❌ 错误：部分 mock —— 只包含你认为需要的字段
const mockResponse = {
  status: 'success',
  data: { userId: '123', name: 'Alice' }
  // 缺少：下游代码使用的 metadata
};

// 之后：当代码访问 response.metadata.requestId 时崩溃
```

**为什么这是错的：**
- **部分 mock 隐藏了结构假设** —— 你只 mock 了你了解的字段
- **下游代码可能依赖于你未包含的字段** —— 静默失败
- **测试通过但集成失败** —— mock 不完整，真实 API 完整
- **虚假的信心** —— 测试对真实行为毫无证明作用

**铁律：** Mock 必须包含现实中存在的完整数据结构，而不仅仅是当前测试用到的字段。

**正确做法：**
```typescript
// ✅ 正确：镜像真实 API 的完整性
const mockResponse = {
  status: 'success',
  data: { userId: '123', name: 'Alice' },
  metadata: { requestId: 'req-789', timestamp: 1234567890 }
  // 真实 API 返回的所有字段
};
```

### 关卡检查

```
在创建 mock 响应之前：
  检查："真实 API 响应包含哪些字段？"

  操作步骤：
    1. 从文档/示例中检查实际 API 响应
    2. 包含系统下游可能消费的所有字段
    3. 验证 mock 与真实响应模式完全匹配

  关键点：
    如果你在创建 mock，你必须理解整个结构
    当代码依赖于遗漏的字段时，部分 mock 会静默失败

  如果不确定：包含所有文档化字段
```

## 反模式 5：把集成测试当成事后补充

**错误示例：**
```
✅ 实现完成
❌ 没有编写测试
"准备测试"
```

**为什么这是错的：**
- 测试是实现的一部分，不是可选的后续工作
- TDD 本可以避免这种情况
- 没有测试就不能声称完成

**正确做法：**
```
TDD 周期：
1. 编写失败的测试
2. 实现代码使其通过
3. 重构
4. 然后才能声称完成
```

## 当 Mock 变得过于复杂时

**警告信号：**
- Mock 设置比测试逻辑还长
- 为了让测试通过而 mock 一切
- Mock 缺少真实组件拥有的方法
- Mock 改变时测试就崩溃

**你的人类搭档的问题：** "我们真的需要在这里用 mock 吗？"

**考虑：** 使用真实组件的集成测试通常比复杂的 mock 更简单

## TDD 防止这些反模式

**为什么 TDD 有帮助：**
1. **先写测试** —— 迫使你思考实际在测试什么
2. **看到它失败** —— 确认测试的是真实行为，而不是 mock
3. **最小化实现** —— 不会混入仅测试使用的方法
4. **真实依赖** —— 在使用 mock 之前，你就看到测试实际需要什么

**如果你在测试 mock 的行为，你就违反了 TDD** —— 你在没有先看到测试针对真实代码失败之前就添加了 mock。

## 快速参考

| 反模式 | 正确做法 |
|--------------|-----|
| 对 mock 元素进行断言 | 测试真实组件或不使用 mock |
| 在生产代码中添加仅测试使用的方法 | 移至测试工具 |
| 在不理解的情况下使用 mock | 先理解依赖关系，最小化使用 mock |
| 不完整的 mock | 完全镜像真实 API |
| 将测试视为事后补充 | TDD —— 先写测试 |
| 过度复杂的 mock | 考虑集成测试 |

## 危险信号

- 断言检查 `*-mock` 的测试 ID
- 仅在测试文件中调用的方法
- Mock 设置占测试的 50% 以上
- 移除 mock 时测试失败
- 无法解释为什么需要 mock
- "为了安全起见"而使用 mock

## 总结

**Mock 是用于隔离的工具，而不是被测试的对象。**

如果 TDD 揭示你在测试 mock 的行为，那你就走错了方向。

正确做法：测试真实行为，或者质疑为什么你一开始要使用 mock。
