# Hermes Agent 高级技能包

> 把 Hermes 从"单 Agent 串行执行"升级成工程级多 Agent 调度系统的两套实战技巧。

## 包含什么

### 1️⃣ AGENTS.md 目录级规则自动注入

让 Hermes 的 `delegate_task` 子 Agent 进入特定目录时，自动读取该目录下的 `AGENTS.md` 或 `.hermes-rules` 文件，按目录规范行事。

**解决的问题**：不同目录有不同编码规范、约束、约定，子 Agent 进错目录容易踩坑。

**效果**：一个项目里前端目录走 TypeScript 规范、后端目录走 Python 规范、DB 目录走 SQL 规范——全自动。

### 2️⃣ Failure Auto-Replan 故障自愈

当 `delegate_task` 子 Agent 执行失败时，自动分析失败原因（文件不存在、超时、权限不足等），调整策略后重试一次，还不成就汇报完整失败链路。

**解决的问题**：子 Agent 一失败就报错中断，没有重试/重规划逻辑。

**效果**：一次性失败 -> 自动分析 -> 换方式重试 -> 成功或完整链路汇报，减少无效会话。

---

## 安装

### 手动安装 skill

```bash
hermes skills install path/to/skills/agents-dir-rules
```

### 通过 personality 启用（推荐）

```bash
# 方式 1：启动时指定
hermes chat --personality smart-replan

# 方式 2：会话中切换
/personality smart-replan
```

或者将 `smart-replan` 设置为默认：

```bash
hermes config set agent.personality smart-replan
```

---

## 快速开始

### AGENTS.md 注入

在项目目录放个规则文件：

```
your-project/
├── src/
│   ├── api/
│   │   ├── AGENTS.md       # <- API 子目录的规则
│   │   └── ...
│   └── db/
│       └── .hermes-rules   # <- DB 目录的规则
└── ...
```

当 Hermes 用 `delegate_task` 把子 Agent 派进 `src/api/`，自动读取 `AGENTS.md` 并注入 context，子 Agent 自动遵守该目录的编码规范。

### 故障自愈重规划

不用任何配置——已启用。当 `delegate_task` 子 Agent 返回失败时，Hermes 自动：

1. 分析 `exit_reason` 判断失败类型
2. 如果可重试 -> 调整策略重试 1 次
3. 如果还不行 -> 报告完整失败链（原始错误 + 重试尝试 + 最终错误）

最多 1 次重试，避免死循环。

---

## 通过 .hermes-agent.yaml 配置项目级规则

在项目根目录放 `.hermes-agent.yaml`：

```yaml
agents:
  default_workdir: "~/projects/my-app"
  always_inject_rules: true
  rules_files:
    - AGENTS.md
    - .hermes-rules
```

---

## 技术原理

Hermes 的 `delegate_task` 会为每个子 Agent 创建完全独立的会话上下文。默认情况下，子 Agent 只知道你传给它的 `goal` 和 `context`。这两个技巧本质上是在 **context 注入层**动手脚：

- **AGENTS.md 注入**：在 `delegate_task` 调用前检查目标目录，把文件规则拼进 context
- **故障自愈**：读取子 Agent 返回的 status/exit_reason/tool_trace，在父 Agent 层做决策循环

不是修改 Hermes 源码，而是利用已有的工具集做编排优化。

---

## License

MIT

---

## 相关资源

- [Hermes Agent](https://github.com/NousResearch/hermes-agent) — 底层框架
- Hermes 使用 `delegate_task` 工具进行子 Agent 调度
