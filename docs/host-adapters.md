# OpenClaw Adapter

## 定位

适配器的职责只有一个：

把统一的 Agent Package 翻译成 OpenClaw 可以消费的结构。

## Adapter Interface

建议统一成这样：

```ts
interface HostAdapter {
  hostId: string;
  detect(): Promise<HostDetectionResult>;
  validate(pkg: AgentPackage): Promise<ValidationResult>;
  export(pkg: AgentPackage, options: ExportOptions): Promise<ExportResult>;
}
```

## 为什么现在只做 OpenClaw

现在只做 OpenClaw 是更合理的范围控制。

原因：

- 你当前已经在稳定使用 OpenClaw agent 体系
- 本机上 OpenClaw 的目录协议最清楚
- Electron Studio 第一版真正需要的是先打通一条完整维护闭环

所以第一阶段不要同时讨论 Codex 和 Claude Code 的导出。

## OpenClaw

### 已知本机结构

从当前机器上看，OpenClaw 管理的 agent 主要涉及：

- `~/.openclaw-agents/repos/<agent>/config.json`
- `~/.openclaw-agents/repos/<agent>/workspace-<agent>/`
- `~/.openclaw-agents/agents.json`
- `~/.openclaw/openclaw.json`

### OpenClaw Adapter 的输出

- `config.json`
- `workspace-<agent>/AGENTS.md`
- `workspace-<agent>/IDENTITY.md`
- `workspace-<agent>/SOUL.md`
- `workspace-<agent>/skills/*`

### OpenClaw Adapter 的职责

- manifest -> `config.json`
- prompt files -> workspace docs
- embedded skills -> workspace skills
- optional registration -> OpenClaw agent registry

### 第一阶段策略

第一阶段只做文件导出，不直接强耦合宿主内部命令行为。  
注册动作可以由 Studio 明确触发。

## Adapter 设计原则

### 1. 先 detect，再 export

适配器要先判断宿主是否存在、目标目录是否存在、当前版本是否兼容。

### 2. export 是可重复执行的

同一个 agent package 重复导出，结果应该可预期。

### 3. 不反向编辑导出产物

不要让用户先改导出产物，再回写 source of truth。  
宿主产物默认视为 generated。

## 你真正想要的结果

最终用户体验应该是：

1. 在 Agent Studio 里维护一个 agent
2. 选择导出到 OpenClaw
3. 点击 Export
4. 得到一个 OpenClaw 可直接使用的版本

而不是一边改 source，一边改 OpenClaw 目录。
