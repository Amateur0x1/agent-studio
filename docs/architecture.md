# Architecture

## 一句话

Agent Studio = 宿主无关的 Agent Package + OpenClaw 适配器 + Electron 可视化管理。

## 系统边界

Agent Studio 不负责替代宿主，也不负责替代模型运行时。

它只负责：

- 定义 agent
- 维护 agent
- 导出 agent 到 OpenClaw

它不负责：

- 运行 OpenClaw 本体
- 替宿主管理消息会话

## 两层设计

### Layer 1: OpenClaw Adapter Layer

这是导出层。

输入：
- Agent Package

输出：
- OpenClaw 可识别的文件结构
- OpenClaw 注册信息
- OpenClaw 专用的桥接 skill / prompt / config

适配器的职责：

- 读取统一定义
- 做字段映射
- 生成 OpenClaw 文件
- 校验导出结果

适配器不应该：

- 持有业务状态
- 修改原始 agent 语义
- 把 OpenClaw 私有结构反向污染回 source of truth

### Layer 2: Studio Layer

这是维护层，由 Electron 提供。

职责：

- 编辑 agent manifest
- 编辑 prompt、identity、rules
- 管理 skills
- 管理 MCP
- 配置 OpenClaw 导出目标
- 执行导出和验证

## Source Of Truth

真正的 source of truth 是 Agent Package，不是任何一个宿主目录。

```text
agent-package/
  agent.json
  prompts/
  skills/
  mcp/
  tools/
```

OpenClaw 目录应该是导出产物。

## 组件图

```text
Agent Package
    |
    +--> adapter-openclaw --> OpenClaw workspace/config
    |
Electron Studio
    |
    +--> edit package
    +--> inspect skills
    +--> inspect MCP/tools
    +--> export via adapters
```

## 最重要的设计原则

### 1. 先统一定义，再谈导出

如果没有统一 Agent Package，最后 OpenClaw 导出目录就会反过来变成事实上的 source of truth。

这样长期一定会失控。

### 2. OpenClaw 特性是 adapter concern，不是 core concern

比如 OpenClaw 要 `config.json + workspace`，这些差异应该被适配器吞掉。

### 3. skills / MCP / tools 是 agent 资产，不是 OpenClaw 资产

OpenClaw 只是消费它们的一种方式。

## 第一阶段推荐实现

### Core

- `agent.json` manifest
- skill registry
- MCP registry
- export plan

### Electron

- agent list
- agent detail editor
- skill manager
- MCP manager
- export panel

### Adapter

- 只做 OpenClaw

## Diting 的位置

Diting 不再是架构本身，而是这个架构里的一个 example agent：

- role: research-agent
- skills: search, shortlist, evidence, export
- adapters: OpenClaw
