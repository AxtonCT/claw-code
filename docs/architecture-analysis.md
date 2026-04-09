# Claw-Code Agent 架构深度分析

## 一、整体架构概览

这个代码仓库是一个用 Rust 重写的 AI 编程助手 CLI（类似 Claude Code），项目代号 `claw`。它采用 **9 个 crate 的 workspace 结构**，核心思路是把一个 AI agent 的运行时拆成高度解耦的模块。

```
rusty-claude-cli (入口 REPL)
    ├── api          (模型通信)
    ├── runtime      (核心循环/权限/会话/MCP/Hook)
    ├── tools        (工具注册和执行)
    ├── commands     (斜杠命令系统)
    ├── plugins      (插件系统)
    ├── telemetry    (遥测/可观测性)
    ├── compat-harness (兼容层)
    └── mock-anthropic-service (测试用假服务)
```

---

## 二、核心设计决策逐个拆解

### 1. 泛型 ConversationRuntime — 对话循环的心脏

```rust
pub struct ConversationRuntime<C, T> {
    session: Session,
    api_client: C,        // 泛型：模型客户端
    tool_executor: T,     // 泛型：工具执行器
    permission_policy: PermissionPolicy,
    hook_runner: HookRunner,
    // ...
}

impl<C: ApiClient, T: ToolExecutor> ConversationRuntime<C, T> {
    pub fn run_turn(&mut self, user_input: impl Into<String>, ...) -> Result<TurnSummary, RuntimeError>;
}
```

**为什么这么设计？**

用 Rust 的泛型 trait bound（`C: ApiClient, T: ToolExecutor`）而不是 trait object（`dyn ApiClient`），这意味着：
- 编译期静态分发，零运行时开销
- 测试时直接注入 mock，不需要任何框架

`ApiClient` trait 只有一个方法 `stream(request) -> Result<Vec<AssistantEvent>>`，`ToolExecutor` 也只有一个 `execute(name, input) -> Result<String>`。**接口极简，职责单一**。

**优点**：
- 极低耦合：换模型提供商、换工具实现，核心循环代码完全不动
- 测试简单：用 struct 实现 trait 就能 mock，不需要 mockall 等框架
- 编译器帮你检查一切：类型不匹配直接报错

**缺点**：
- 泛型传染：整个调用链上游都得带着 `<C, T>` 的泛型参数，代码签名变长
- 不能在运行时动态切换实现（比如热切换到另一个 provider），得用 enum dispatch 绕

---

### 2. 会话循环（run_turn）— Agent 的执行模型

```
用户输入
  ↓
push 到 Session
  ↓
loop {
    构建 ApiRequest（system prompt + 历史消息）
    ↓
    ApiClient::stream() → 拿到助手回复
    ↓
    解析出 tool_use 请求
    ↓
    对每个 tool:
        1. 跑 PreToolUse hook（可以改 input、拒绝、取消）
        2. 检查权限（deny rules → hook override → allow rules → ask 用户 → 模式判断）
        3. ToolExecutor::execute()
        4. 跑 PostToolUse / PostToolUseFailure hook
        5. 把结果 push 回 Session
    ↓
    如果没有 pending tools，break
    否则继续循环（让模型看到工具结果后再决定下一步）
}
  ↓
可能触发自动压缩（超 100K token 时）
  ↓
返回 TurnSummary
```

**为什么是同步循环而不是 event-driven？**

这是一个有意为之的设计。Agent 的本质是 **请求-响应-工具-请求** 的线性链条，每一步都依赖上一步的结果。用 async event 系统只会增加复杂度，不会带来并行收益（模型 API 本身是串行的）。

**关键设计点**：
- **max_iterations 保护**：防止模型陷入无限循环调用工具
- **自动压缩**：当 session 累积超过约 100K input tokens 时，自动触发 compaction，删除旧消息但保留摘要
- **工具结果直接 push 回 session**：模型下一轮能看到所有历史，保持对话连贯

**优点**：简单可预测、容易调试、状态变化线性可追踪
**缺点**：不能并行执行多个工具（一次 turn 里的 tool_use 是串行的）

---

### 3. 权限系统 — 三层防线

```
第一层：Hook 拦截
  PreToolUse hook 返回 Allow/Deny/Ask → 直接覆盖后续判断

第二层：静态规则
  deny_rules → 直接拒绝
  allow_rules → 直接放行
  ask_rules → 转交给 PermissionPrompter

第三层：模式匹配
  ReadOnly < WorkspaceWrite < DangerFullAccess
  每个工具声明自己需要的最低权限级别
  当前模式不够 → 要么拒绝，要么问用户
```

**为什么要三层？**

因为不同场景需要不同粒度的控制：
- **Hook 层**：给自动化集成用的。比如 CI 里可以写个 hook 自动放行所有 read 操作，不用人盯着
- **规则层**：给项目配置用的。比如 `.claude/settings.json` 里写 "allow bash(grep *)" 让特定命令自动通过
- **模式层**：给最终用户用的。启动时选个模式，大多数情况不用再操心

**PermissionPrompter 是 trait**：

```rust
pub trait PermissionPrompter {
    fn decide(&mut self, request: &PermissionRequest) -> PermissionPromptDecision;
}
```

这让权限确认可以是终端交互、GUI 弹窗、或者测试里的自动回答。解耦得很干净。

**优点**：
- 防御纵深，安全性好
- 灵活度高，每一层都可以独立配置
- Hook 层让第三方集成不用改核心代码

**缺点**：
- 三层叠加后调试起来比较复杂——"为什么这个工具被拒绝了？"需要查 hook 结果、规则匹配、模式比较
- 规则的优先级关系不够直观：deny 总是最先检查，但 hook override 又可以覆盖一切

---

### 4. Hook 系统 — 工具生命周期的切面

```
PreToolUse → 工具执行前
PostToolUse → 工具执行后
PostToolUseFailure → 工具执行失败后
```

每个 hook 是一个外部 shell 命令，通过 stdin 接收 JSON（工具名、输入等），通过 stdout 输出 JSON（允许/拒绝/修改输入等）。

**为什么用子进程而不是内嵌脚本引擎？**

- **语言无关**：hook 可以是 Python、Node、Bash，任何能读写 JSON 的东西都行
- **隔离性强**：hook 崩溃不会 crash agent 主进程
- **安全边界清晰**：hook 只能通过 stdin/stdout 协议交互，不能直接访问 agent 内存

**HookRunResult 能做的事**：
- `denied/failed/cancelled`：阻止工具执行
- `permission_override`：覆盖权限决策
- `updated_input`：修改工具的输入（比如自动补全路径）
- `messages`：附加信息反馈给模型

**优点**：极强的可扩展性，不改一行 Rust 就能注入行为
**缺点**：每次工具调用都要 fork 子进程，性能开销不小；调试 hook 问题需要查 agent 日志 + hook 进程日志

---

### 5. 工具注册系统 — 三来源合并

```rust
pub struct GlobalToolRegistry {
    plugin_tools: Vec<PluginTool>,      // 来自插件
    runtime_tools: Vec<RuntimeToolDefinition>,  // 来自 MCP 等运行时
    enforcer: Option<PermissionEnforcer>,
    // + 内置 mvp_tool_specs()
}
```

工具有三个来源：
1. **内置工具**（11 个）：bash, read_file, write_file, edit_file, glob_search, grep_search, WebFetch, WebSearch, TodoWrite, Skill, RemoteTrigger
2. **插件工具**：通过 PluginManifest 声明，以子进程方式执行
3. **MCP 工具**：通过 MCP 协议发现的远程工具，带 server 前缀命名

**冲突检测**：
```rust
if builtin_names.contains(&name) {
    return Err("plugin tool conflicts with a built-in tool name");
}
```
内置工具名不可覆盖，插件之间也不能重名。简单粗暴但有效。

**为什么用全局单例注册表（OnceLock）？**

```rust
fn global_lsp_registry() -> &'static LspRegistry {
    static REGISTRY: OnceLock<LspRegistry> = OnceLock::new();
    REGISTRY.get_or_init(LspRegistry::new)
}
```

6 个全局注册表：LSP、MCP、Team、Cron、Task、Worker。一次初始化，全局共享。

**优点**：简单，避免到处传引用；一个 session 内工具列表稳定
**缺点**：全局可变状态是测试的天敌——并行测试可能互相污染；运行时没法安全地动态增删工具

---

### 6. MCP 集成 — 开放的工具扩展协议

支持 5 种传输方式：
- **Stdio**：本地子进程，JSON-RPC over stdin/stdout
- **SSE**：HTTP Server-Sent Events
- **WebSocket**：全双工 WebSocket
- **SDK**：命名 SDK 服务
- **ManagedProxy**：上游代理端点

**降级模式（Degraded Mode）** 是一个亮点：

```rust
pub struct McpDegradedReport {
    // 记录哪些 server 挂了、在哪个阶段挂的、什么错误
}
```

当部分 MCP server 启动失败时，agent 不会整个挂掉，而是记录降级报告继续工作。这对生产环境至关重要——你不希望一个坏掉的 MCP server 导致整个 agent 不可用。

**优点**：真正的开放架构，任何人可以写 MCP server 来扩展 agent 能力
**缺点**：MCP stdio 代码巨大（2928 行），是整个 runtime 最复杂的模块；多 server 管理的复杂度高

---

### 7. Session 持久化 — JSONL + 原子写入

```rust
pub struct Session {
    pub messages: Vec<ConversationMessage>,
    pub compaction: Option<SessionCompaction>,
    pub fork: Option<SessionFork>,
    pub workspace_root: Option<PathBuf>,
    pub prompt_history: Vec<SessionPromptEntry>,
}
```

Session 用 JSONL 格式持久化，支持：
- **原子写入**：写临时文件再 rename，不怕断电丢数据
- **日志轮转**：超过 256KB 自动轮转，最多保留 3 个旧文件
- **workspace_root 绑定**：防止多个 agent 实例写错目录

**Compaction（压缩）机制**：
当 session token 数超阈值（默认 100K），自动删除旧消息，只保留摘要。这解决了 LLM context window 有限的根本问题。

**Fork 机制**：
Session 可以从父 session fork 出来，记录来源。适合分支探索场景。

**优点**：JSONL 格式简单、可追加、易调试
**缺点**：没有数据库，并发写入要靠文件锁；大 session 的全量写入（而非增量）可能有 IO 瓶颈

---

### 8. 配置系统 — 三级级联

```
User (~/.claude/settings.json)
  ← 被 Project (.claude/settings.json) 覆盖
    ← 被 Local (~/.local/share/opencode/settings.json) 覆盖
```

最终合并成 `RuntimeConfig`，再从中提取 `RuntimeFeatureConfig`（hooks、plugins、mcp、oauth、permissions、sandbox 等结构化配置）。

**为什么这种分层？**

- **User 级**：你的全局偏好（比如总是用某个模型）
- **Project 级**：团队共享的配置（比如这个项目需要哪些 MCP server）
- **Local 级**：你这台机器的特殊设置（比如本地 proxy 地址）

这是跟 git config 学的：global < repo < local 的覆盖链。

**优点**：团队配置和个人配置完美分离
**缺点**：三层合并的行为不容易预测——"这个配置到底从哪来的？"需要查三个文件

---

### 9. 沙箱 & 工作空间边界

```rust
pub enum FilesystemIsolationMode { ... }
pub struct SandboxConfig { ... }
pub struct PermissionEnforcer { ... }  // 检查路径是否在 workspace 内
```

- **Bash 命令**走 Linux sandbox（可能是 `bwrap` 或类似机制），限制文件系统访问
- **文件操作**（read/write/edit/glob/grep）都会检查路径是否在 `workspace_root` 内
- **容器环境检测**：自动识别是否在 Docker/容器内运行，调整沙箱策略

**为什么内置沙箱而不是依赖外部隔离？**

因为 agent 可以执行任意 bash 命令——这是它的核心能力，但也是最大风险。纯靠权限弹窗不够，必须有系统级的硬隔离。

---

## 三、架构的整体优缺点

### 优点总结

| 维度 | 评价 |
|------|------|
| **安全性** | 三层权限 + 工作空间边界 + 沙箱 + hook 拦截，防御纵深很到位 |
| **可扩展性** | MCP + 插件 + hook 三种扩展机制，覆盖不同粒度的需求 |
| **可测试性** | 泛型 trait 让 mock 注入极其自然，不需要测试框架 |
| **类型安全** | `forbid(unsafe_code)` + 严格 clippy lint + Rust 所有权系统 |
| **容错性** | MCP 降级模式、session 原子写入、hook 进程隔离 |
| **模块化** | 9 个 crate 职责清晰，依赖方向单一（cli → runtime → api） |

### 缺点 / 需要关注的点

| 维度 | 问题 |
|------|------|
| **复杂度** | runtime crate 28K 行、CLI main.rs 11K 行，部分单文件过大（mcp_stdio 3K 行、config 2K 行） |
| **全局状态** | 6 个 OnceLock 全局注册表，测试隔离困难 |
| **同步模型** | 工具串行执行，不能并行跑多个不相关的工具 |
| **泛型传染** | `ConversationRuntime<C, T>` 的泛型参数沿调用链向上传播 |
| **Hook 性能** | 每次工具调用都可能 fork 多个子进程跑 hook |
| **配置调试** | 三级级联配置 + hook override + 权限规则，出问题时定位链条长 |

---

## 四、架构思考——从 Agent 设计的角度

### 为什么 Agent 架构的核心是"循环"而不是"图"？

很多人一听 Agent 就想到 DAG（有向无环图）执行引擎。但这个项目选择了最朴素的 **while loop**：

```
while 有 pending tools {
    调 API → 解析工具请求 → 执行工具 → 把结果喂回去
}
```

原因很实际：**LLM 本身就是循环的决策者**。它看完上一轮的工具结果，自己决定下一步调哪个工具。Agent 不需要预先规划执行图——模型就是规划器。runtime 的职责是执行模型的决策，而不是替代模型做决策。

### "工具即能力边界"的设计哲学

这个 Agent 的全部能力由工具定义：
- 能读文件，因为有 `read_file` 工具
- 能搜索，因为有 `grep_search` 工具
- 能访问 GitHub，因为有 MCP server 提供 GitHub 工具

**模型本身没有任何"内置能力"**，所有副作用都通过工具系统走。这意味着：
- 权限控制只需要在工具层做，不用侵入模型层
- 新增能力就是注册新工具，不用改 runtime
- 审计只需要看工具调用日志

这是一个正确的架构决策，但它的代价是工具注册和发现系统必须足够强大——这也是为什么 MCP 集成和插件系统如此复杂。

### 为什么用 Rust？

对于一个 Agent 运行时来说，Rust 带来的核心好处：
1. **内存安全无 GC**：agent 可能长时间运行，不会有 GC 暂停
2. **`forbid(unsafe_code)`**：工具执行层面没有内存安全漏洞
3. **编译期保证**：trait bound 确保组件合约在编译时验证
4. **二进制分发**：一个 binary 搞定，不需要 Node/Python 运行时

代价是开发速度和生态。比如 MCP 的 JSON-RPC 处理在 TypeScript 里三行搞定的事，在 Rust 里需要大量样板代码（mcp_stdio.rs 就有 2928 行）。

---

## 五、总结

这个架构的核心洞见是：**Agent 的本质是一个带权限控制的工具调用循环**。

它没有过度工程化——没有复杂的状态机、没有执行图引擎、没有自定义 DSL。它把复杂度放在了真正需要的地方：权限安全、工具扩展、容错降级。

如果要用一句话概括：这是一个**工程上务实、安全上严谨、扩展上开放**的 Agent 架构。
