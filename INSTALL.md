# skills 目录使用方式

## 方式一：直接复制 Skill

```bash
mkdir -p ~/.hermes/skills/software-development/agents-dir-rules/
cp skills/agents-dir-rules/SKILL.md ~/.hermes/skills/software-development/agents-dir-rules/
```

然后会话中加载：

```
/skill agents-dir-rules
```

## 方式二：通过 personality 启用（推荐）

将 `personalities/smart-replan.yaml` 的内容合并到 `~/.hermes/config.yaml` 的 `agent.personalities` 下：

```bash
hermes config edit
```

添加后，启动时指定：

```bash
hermes chat --personality smart-replan
```

或设为默认：

```bash
hermes config set agent.personality smart-replan
```

## 方式三：通过 Hermes skills hub

（如果已发布到官方 registry）

```bash
hermes skills install agents-dir-rules
```
