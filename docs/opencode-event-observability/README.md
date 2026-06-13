# OpenCode 事件流观测插件设计文档

本文档集保存当前会话中确认过的 OpenCode 事件流观测插件方案。它和 OpenSpec change `add-opencode-event-stream-observability` 配套使用：

- OpenSpec change 负责记录变更提案、能力规格和实施任务。
- 本目录负责保存设计讨论中的架构、事件模型、存储、UI、采集安全和实施里程碑。

## 设计文档

1. [设计 1：总体架构](./01-overall-architecture.md)
2. [设计 2：事件模型与 OpenCode 映射](./02-event-model-and-opencode-mapping.md)
3. [设计 3：存储 Schema 与查询设计](./03-storage-schema-and-query-design.md)
4. [设计 4：UI 信息架构与回放交互](./04-ui-information-architecture-and-replay.md)
5. [设计 5：采集流程、错误处理、安全脱敏和扩展接口](./05-capture-error-handling-redaction-and-extension.md)
6. [设计 6：里程碑、验收标准、风险和实施顺序](./06-milestones-acceptance-risks-and-sequencing.md)

## 已确认的核心方向

- 第一版采用本地轻量 MVP。
- 先通过 OpenCode plugin 观测 OpenCode。
- 优先支持执行序列回放和调试复盘。
- 性能和成本信息先作为事件 metadata 采集，UI 二期强化。
- 存储采用双写 JSONL + SQLite。
- 第一版实现为插件内采集 + 本地 collector 库 + 内置 UI，但内部边界按未来独立 daemon 形态设计。

## OpenSpec 关联

相关 OpenSpec change 位于：

`openspec/changes/add-opencode-event-stream-observability/`

其中：

- `proposal.md` 说明变更动机与影响。
- `design.md` 记录工程设计摘要。
- `specs/opencode-event-observability/spec.md` 记录可测试能力规格。
- `tasks.md` 记录实施任务清单。
