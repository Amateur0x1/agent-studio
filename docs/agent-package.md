# Agent Package

## 定义

Agent Package 是 Agent Studio 的统一数据结构。  
它描述一个 agent 是谁、拥有什么能力、依赖哪些 skill / MCP / tool，以及如何导出到 OpenClaw。

## 推荐目录

```text
agent/
  agent.json
  prompts/
    system.md
    identity.md
    rules.md
  skills/
    <skill-id>/
      SKILL.md
      scripts/
      references/
  mcp/
    servers.json
  tools/
    tools.json
```

## 最小 manifest

```json
{
  "id": "diting",
  "name": "Diting",
  "role": "research-agent",
  "description": "Search and evidence agent",
  "prompts": {
    "system": "prompts/system.md",
    "identity": "prompts/identity.md",
    "rules": "prompts/rules.md"
  },
  "skills": [
    "research-workflow",
    "youtube-transcript"
  ],
  "mcpServers": [
    "tikhub",
    "defuddle"
  ],
  "tools": [],
  "exports": {
    "openclaw": {
      "enabled": true
    }
  }
}
```

## 字段设计

### 基础字段

- `id`: 稳定标识，不随宿主变化
- `name`: 展示名
- `role`: 角色类型，例如 `research-agent`
- `description`: 简述

### prompts

只存引用，不把长 prompt 直接塞进 JSON。

原因：

- 更易读
- 更容易版本控制
- 更适合 Studio 编辑

### skills

这里存 skill id，不存宿主路径。

路径解析属于 adapter 的职责。

### mcpServers

这里是逻辑依赖，不是宿主配置副本。

例如 `tikhub` 只是“需要这个能力”，至于在 OpenClaw 里对应哪个路径、哪个配置文件，由 adapter 决定。

### exports

这里声明导出意图和少量 OpenClaw 选项。

例如：

```json
{
  "exports": {
    "openclaw": {
      "enabled": true,
      "workspaceName": "my-mind-diting"
    }
  }
}
```

## Package 和 OpenClaw 的关系

```text
Agent Package = canonical source
Host Export = generated artifact
```

生成后的宿主文件允许被查看，但不应该被当成主编辑入口。

## Skill 的归属

一个 skill 可以：

- 内嵌在某个 agent package 下
- 存在于共享 skill registry 中

第一阶段建议都按 agent package 内嵌处理，先简单。

后面如果要共享，可增加：

- `skillSource: embedded | shared`

## 为什么这套结构适合你

因为它把三个容易混的东西拆开了：

- agent 定义
- 宿主导出
- 本地运行细节

这样 Diting、Muse、未来任何 agent 都能复用同一套维护方式。
