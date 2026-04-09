# Electron Studio

## 定位

Electron 不是运行 agent 的地方，而是维护 agent 的地方。

它是一个本地可视化工作台，方便你管理：

- agent
- skills
- MCP
- tools
- OpenClaw exports

## 为什么用 Electron

因为这个产品天然需要：

- 本地文件系统读写
- 调用 CLI / 脚本
- 检查 MCP 配置
- 管理宿主导出目录
- 可视化查看 skills 和 prompt

## Studio 的主要页面

### 1. Agent List

展示所有 agent package。

字段：

- id
- name
- role
- enabled exports
- last export status

### 2. Agent Editor

编辑：

- 基本信息
- prompts
- identity
- rules

### 3. Skill Manager

管理：

- 内嵌 skills
- skill 文件结构
- skill 脚本与 references
- 默认启用状态

### 4. MCP Manager

管理：

- mcp server 逻辑依赖
- 环境变量需求
- 宿主映射关系
- 连通性检查

### 5. Export Center

选择：

- 导出到 OpenClaw 的哪个目标目录
- 是否注册
- 是否覆盖

### 6. Diff / Validate View

在导出前给你看：

- 哪些文件会生成
- 哪些字段不兼容
- 哪些 skill 在目标宿主不可用

## 数据存储建议

Studio 自己维护一个本地工程目录，不直接把运行态目录当数据库。

建议：

- agent package 用文件存储
- studio 元数据用 SQLite

例如：

```text
~/Library/Application Support/AgentStudio/
  app.db
  cache/
  logs/
```

## 与 Diting 的关系

在这个设计里，Diting 只是 `examples/diting` 这样的一个 agent package。  
也就是说，未来你可以在同一个 Studio 里维护：

- Diting
- Muse
- 主事人
- 任何其他 agent

## 第一阶段 UI 范围

先做够用，不做大而全：

1. Agent list
2. Agent editor
3. Skill manager
4. Export center

MCP health 和高级 diff 可以第二阶段再做。
