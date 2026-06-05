# Svelte Todo List - 实现计划

使用 `superpowers:subagent-driven-development` Skill 执行此计划。

## 上下文

使用 Svelte 构建一个待办事项应用。完整规格见 `design.md`。

## 任务

### 任务 1：项目初始化

使用 Vite 创建 Svelte 项目。

**执行：**
- 运行 `npm create vite@latest . -- --template svelte-ts`
- 使用 `npm install` 安装依赖
- 验证开发服务器正常运行
- 清理 App.svelte 中的默认 Vite 模板内容

**验证：**
- `npm run dev` 启动服务器
- 应用显示简短的 "Svelte Todos" 标题
- `npm run build` 构建成功

---

### 任务 2：Todo Store

创建用于待办事项状态管理的 Svelte store。

**执行：**
- 创建 `src/lib/store.ts`
- 定义包含 id、text、completed 的 `Todo` 接口
- 创建包含初始空数组的 writable store
- 导出函数：`addTodo(text)`、`toggleTodo(id)`、`deleteTodo(id)`、`clearCompleted()`
- 创建 `src/lib/store.test.ts`，包含每个函数的测试

**验证：**
- 测试通过：`npm run test`（如需则安装 vitest）

---

### 任务 3：localStorage 持久化

为待办事项添加持久化层。

**执行：**
- 创建 `src/lib/storage.ts`
- 实现 `loadTodos(): Todo[]` 和 `saveTodos(todos: Todo[])`
- 优雅处理 JSON 解析错误（返回空数组）
- 与 store 集成：初始化时加载，变更时保存
- 添加 load/save/错误处理的测试

**验证：**
- 测试通过
- 手动测试：添加待办事项，刷新页面，待办事项仍然存在

---

### 任务 4：TodoInput Component

创建用于添加待办事项的输入组件。

**执行：**
- 创建 `src/lib/TodoInput.svelte`
- 文本输入绑定到本地状态
- 添加按钮调用 `addTodo()` 并清空输入
- 回车键也可提交
- 输入为空时禁用添加按钮
- 添加组件测试

**验证：**
- 测试通过
- 组件正确渲染输入框和按钮

---

### 任务 5：TodoItem Component

创建单个待办事项组件。

**执行：**
- 创建 `src/lib/TodoItem.svelte`
- 属性：`todo: Todo`
- 复选框切换完成状态（调用 `toggleTodo`）
- 完成时文字显示删除线
- 删除按钮（X）调用 `deleteTodo`
- 添加组件测试

**验证：**
- 测试通过
- 组件正确渲染复选框、文字和删除按钮

---

### 任务 6：TodoList Component

创建列表容器组件。

**执行：**
- 创建 `src/lib/TodoList.svelte`
- 属性：`todos: Todo[]`
- 为每个待办事项渲染 TodoItem
- 列表为空时显示 "No todos yet"
- 添加组件测试

**验证：**
- 测试通过
- 组件渲染 TodoItem 列表

---

### 任务 7：FilterBar Component

创建筛选和状态栏组件。

**执行：**
- 创建 `src/lib/FilterBar.svelte`
- 属性：`todos: Todo[]`、`filter: Filter`、`onFilterChange: (f: Filter) => void`
- 显示计数："X items left"（未完成数量）
- 三个筛选按钮：All、Active、Completed
- 当前激活的筛选按钮有视觉高亮
- "Clear completed" 按钮（无已完成事项时隐藏）
- 添加组件测试

**验证：**
- 测试通过
- 组件渲染计数、筛选按钮和清除按钮

---

### 任务 8：应用集成

在 App.svelte 中组装所有组件。

**执行：**
- 导入所有组件和 store
- 添加筛选状态（默认：'all'）
- 根据筛选状态计算过滤后的待办事项列表
- 渲染：标题、TodoInput、TodoList、FilterBar
- 为每个组件传递相应的属性

**验证：**
- 应用渲染所有组件
- 添加待办事项功能正常
- 切换完成状态功能正常
- 删除功能正常

---

### 任务 9：筛选功能

确保筛选功能端到端可用。

**执行：**
- 验证筛选按钮改变显示的待办事项
- 'all' 显示所有待办事项
- 'active' 仅显示未完成的待办事项
- 'completed' 仅显示已完成的待办事项
- 清除已完成事项并在需要时重置筛选状态
- 添加集成测试

**验证：**
- 筛选测试通过
- 手动验证所有筛选状态

---

### 任务 10：样式与美化

添加 CSS 样式提升可用性。

**执行：**
- 按照设计稿样式化应用
- 已完成的待办事项添加删除线和柔和颜色
- 当前激活的筛选按钮高亮
- 输入框获得焦点时显示样式
- 删除按钮悬停时显示（移动端始终显示）
- 响应式布局

**验证：**
- 应用视觉上可用
- 样式不影响功能

---

### 任务 11：端到端测试

为完整用户流程添加 Playwright 测试。

**执行：**
- 安装 Playwright：`npm init playwright@latest`
- 创建 `tests/todo.spec.ts`
- 测试流程：
  - 添加待办事项
  - 完成待办事项
  - 删除待办事项
  - 筛选待办事项
  - 清除已完成事项
  - 持久化（添加、刷新、验证）

**验证：**
- `npx playwright test` 测试通过

---

### 任务 12：README

编写项目文档。

**执行：**
- 创建 `README.md`，包含以下内容：
  - 项目描述
  - 安装：`npm install`
  - 开发：`npm run dev`
  - 测试：`npm test` 和 `npx playwright test`
  - 构建：`npm run build`

**验证：**
- README 准确描述项目
- 各项指令均可正常运行
