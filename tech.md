# Tech Plan

## 1. 目标

Agent Studio 的目标不是运行 agent，而是**管理 agent**。

当前阶段只聚焦一个闭环：

```text
定义 agent -> 可视化维护 -> 导出到 OpenClaw
```

## 2. 核心判断

现在最容易出问题的点不是 agent 能力本身，而是“定义和运行态混在一起”。

典型症状：

- OpenClaw workspace 既是运行目录，又像源码目录
- skills、MCP、prompt 分散在不同地方
- 手工改过 OpenClaw 目录之后，很难知道哪里才是真正的 source of truth

所以这次技术设计的核心是：

### 2.1 Source Of Truth 只有一个

真正的 source of truth 是 `Agent Package`，不是 OpenClaw 导出目录。

### 2.2 OpenClaw 是导出目标

OpenClaw 目录是 generated artifact。

### 2.3 Electron 是维护工具

Electron 负责编辑、检查、导出，不负责承载 agent 的运行逻辑。

## 3. 系统边界

### 3.1 Agent Studio 负责什么

- 定义 agent
- 维护 prompt / rules / identity
- 维护 skills
- 维护 MCP 依赖
- 校验 agent package
- 导出到 OpenClaw

### 3.2 Agent Studio 不负责什么

- 不运行 OpenClaw 本体
- 不替 OpenClaw 管理会话
- 不替 OpenClaw 管理消息路由
- 不做多宿主兼容

## 4. 总体架构

当前架构只保留两层：

### Layer 1: Agent Package

宿主无关的 agent 定义。

### Layer 2: Studio + OpenClaw Adapter

- Studio: 可视化维护
- Adapter: 导出到 OpenClaw

结构如下：

```text
Agent Package
    |
    +--> validate
    |
    +--> adapter-openclaw
              |
              +--> config.json
              +--> workspace-<agent>/
              +--> skills/*
              +--> optional registration
```

## 5. Agent Package 设计

## 5.1 目录结构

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

## 5.2 Manifest 原则

`agent.json` 只存结构化元数据，不直接塞长 prompt 正文。

原因：

- 便于编辑
- 便于版本控制
- 便于 Studio 可视化展示

## 5.3 最小 manifest

```json
{
  "id": "diting",
  "name": "Diting",
  "role": "research-agent",
  "description": "Search, shortlist, and evidence agent.",
  "prompts": {
    "system": "prompts/system.md",
    "identity": "prompts/identity.md",
    "rules": "prompts/rules.md"
  },
  "skills": [
    "research-workflow",
    "hackernews",
    "youtube-transcript",
    "defuddle"
  ],
  "mcpServers": [
    "tikhub"
  ],
  "tools": [],
  "exports": {
    "openclaw": {
      "enabled": true
    }
  }
}
```

## 5.4 字段说明

### `id`

稳定标识，用于：

- package id
- OpenClaw agent id
- workspace name

建议约束为：

- 小写
- kebab-case

### `name`

给 Studio 和 OpenClaw 展示的人类可读名称。

### `role`

标记 agent 类型，例如：

- `research-agent`
- `writing-agent`
- `ops-agent`

### `prompts`

使用文件引用：

- `system`
- `identity`
- `rules`

### `skills`

只存 skill id，不存 OpenClaw 路径。

### `mcpServers`

表示逻辑依赖，不直接等价于 OpenClaw 配置副本。

### `exports.openclaw`

表示这个 agent 是否允许导出到 OpenClaw，以及少量导出选项。

## 6. OpenClaw Adapter 设计

## 6.1 目标

把 `Agent Package` 转成 OpenClaw 当前机器可以消费的结构。

根据当前本机已有 OpenClaw 目录，适配器输出至少要覆盖：

- `~/.openclaw-agents/repos/<agent>/config.json`
- `~/.openclaw-agents/repos/<agent>/workspace-<agent>/`
- 可选更新：
  - `~/.openclaw-agents/agents.json`
  - `~/.openclaw/openclaw.json`

## 6.2 输入输出映射

### Package -> OpenClaw Repo

```text
agent.json
  -> config.json

prompts/system.md
  -> workspace-<id>/AGENTS.md 或 SOUL/规则组合文件

prompts/identity.md
  -> workspace-<id>/IDENTITY.md

prompts/rules.md
  -> workspace-<id>/SOUL.md 或 rules section

skills/<skill-id>
  -> workspace-<id>/skills/<skill-id>
```

### 字段映射建议

```text
agent.id        -> config.id
agent.name      -> config.name
agent.skills    -> config.skills
agent.id        -> workspace name / agentDir key
```

## 6.3 导出策略

分两步：

### Step 1: 文件导出

只负责生成：

- repo 目录
- workspace 目录
- config.json
- skills
- prompt docs

### Step 2: 宿主注册

显式选择是否执行注册：

- 更新 `agents.json`
- 更新 `openclaw.json`

这样能避免 Studio 一开始就强耦合 OpenClaw 的内部状态。

## 6.4 适配器接口

```ts
interface OpenClawAdapter {
  detect(): Promise<DetectResult>;
  validate(pkg: AgentPackage): Promise<ValidationResult>;
  exportFiles(pkg: AgentPackage, target: ExportTarget): Promise<FileExportResult>;
  register(pkg: AgentPackage, target: ExportTarget): Promise<RegisterResult>;
}
```

## 6.5 校验项

导出前至少做这些校验：

- `agent.json` 合法
- prompt 文件都存在
- skill 目录都存在
- skill 内是否有 `SKILL.md`
- OpenClaw 目标目录是否存在
- 目标导出是否会覆盖已有 agent

## 7. Electron Studio 设计

## 7.1 定位

Electron 是维护端，不是运行端。

它负责把文件结构变成可视化工作流。

## 7.2 第一阶段页面

### 1. Agent List

展示所有 agent packages。

字段：

- id
- name
- role
- OpenClaw export enabled
- last export status

### 2. Agent Editor

编辑：

- 基础信息
- system / identity / rules 文件
- exports.openclaw 配置

### 3. Skill Manager

管理：

- skills 列表
- 每个 skill 的文件完整性
- `SKILL.md`
- scripts
- references

### 4. MCP Manager

管理：

- 逻辑依赖的 mcp server
- 描述
- 环境变量需求
- OpenClaw 映射说明

### 5. Export Center

负责：

- validate
- 预览生成文件
- 执行 export
- 执行 register

## 7.3 本地存储

Studio 本身建议保留一份本地状态存储，但不要把 OpenClaw 目录当数据库。

建议：

```text
~/Library/Application Support/AgentStudio/
  app.db
  cache/
  logs/
```

其中：

- package 本体仍然用文件存储
- Studio UI 状态、最近导出记录可以用 SQLite

## 8. 目录建议

项目目录：

```text
agent-studio/
  apps/
    desktop/
  packages/
    adapter-openclaw/
  schemas/
    agent-manifest.schema.json
  examples/
    diting/
  docs/
  tech.md
```

## 9. 开发顺序

第一阶段建议按这个顺序推进：

### Phase 1: 定义

- 定死 `agent.json`
- 定死 OpenClaw 映射规则
- 定死导出目录约束

### Phase 2: Adapter

- 实现 `validate`
- 实现 `exportFiles`
- 先不做 UI

### Phase 3: Registration

- 实现 OpenClaw 注册
- 支持增量更新

### Phase 4: Electron

- 做 agent list
- 做 agent editor
- 做 export center

## 10. 当前非目标

当前明确不做：

- Codex 导出
- Claude Code 导出
- 通用多宿主抽象框架
- 云端同步
- 在线 marketplace

先把一条 OpenClaw 闭环打透。

## 11. Diting 和 Muse 的关系

在这个架构里：

- Diting 是一个 agent package
- Muse 也是一个 agent package
- Agent Studio 只是维护工具

这样之后你就不会再把“agent 本身”和“管理 agent 的系统”混在一起。

## 12. 最终结果

你真正要得到的是这个工作方式：

1. 在 Agent Studio 里创建或编辑 agent
2. 维护 prompts / skills / MCP
3. 点击导出到 OpenClaw
4. OpenClaw 里得到稳定可运行的 agent

而不是继续手工维护一堆散落的 workspace、repo 和运行目录。
