# Agent Studio

Agent Studio 是一个用于**可视化维护 agent** 的桌面工作台。

当前阶段它只做一件事：

- 维护统一定义的 agent package，并导出到 OpenClaw

它**不是** Diting 专属项目。  
Diting、Muse、未来其他 agent，都只是 Agent Studio 里的不同 agent package。

## 当前定位

当前技术范围刻意收紧，只保留两层：

1. `Agent Package`
   宿主无关的 agent 定义，是唯一 source of truth。
2. `OpenClaw Adapter + Electron Studio`
   Electron 负责可视化维护，OpenClaw Adapter 负责导出。

也就是说：

```text
Agent Package -> Agent Studio -> OpenClaw
```

而不是：

```text
直接在 OpenClaw 目录里手工维护 agent
```

## 这个项目解决什么问题

现在维护 agent 的过程很容易变乱：

- prompt 分散在不同目录
- skills 和脚本分散在 workspace 里
- MCP 依赖没有统一入口
- OpenClaw 导出目录容易反过来变成 source of truth

Agent Studio 的目标是把这些问题收束成一个清晰模型：

- 统一定义 agent
- 可视化维护 agent
- 一键导出到 OpenClaw

## 当前设计结论

- `Agent Package` 是 canonical source
- `OpenClaw` 是导出目标，不是主编辑入口
- `Electron` 是维护工具，不是 agent runtime
- `Diting` / `Muse` 是 example agents，不是系统中心

## 文档

- [`tech.md`](/Users/zhourongchang/self/agent-studio/tech.md)
- [`docs/architecture.md`](/Users/zhourongchang/self/agent-studio/docs/architecture.md)
- [`docs/agent-package.md`](/Users/zhourongchang/self/agent-studio/docs/agent-package.md)
- [`docs/host-adapters.md`](/Users/zhourongchang/self/agent-studio/docs/host-adapters.md)
- [`docs/electron-studio.md`](/Users/zhourongchang/self/agent-studio/docs/electron-studio.md)

## 目录结构

```text
agent-studio/
  apps/
    desktop/                  # Electron app
  packages/
    adapter-openclaw/         # OpenClaw 导出适配器
  schemas/
    agent-manifest.schema.json
  examples/
    diting/
  docs/
  tech.md
```

## 示例

当前示例 agent 在：

- [`examples/diting/agent.json`](/Users/zhourongchang/self/agent-studio/examples/diting/agent.json)

它说明的是：

- Diting 只是一个 agent package
- 它可以被 Agent Studio 管理
- 它可以被导出到 OpenClaw

## 第一阶段目标

第一阶段只做 OpenClaw 闭环：

1. 定义稳定的 `agent.json`
2. 定义 OpenClaw 导出映射
3. 实现最小导出器
4. 再做 Electron 界面

## 暂不做

- 不做 Codex 导出
- 不做 Claude Code 导出
- 不做通用多宿主注册中心
- 不做云端同步

先把一条链路打透。
