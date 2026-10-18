# Flowpocus Wiki

Flowpocus 是一个实时协同画布。React Flow 负责渲染，Yjs 保存文档，Hocuspocus 负责同步和持久化。人在浏览器里编辑，agent 通过服务端的 Canvas Commands（HTTP、CLI、MCP）编辑同一张画布。

快速上手看仓库的 [README](https://github.com/SweetRetry/flowpocus#readme)。这里放的是 README 装不下的东西，比如为什么这样设计，以及一路上踩过的坑。

## 文章

- [2026 年 10 月复盘](Retrospective-2026-10)。项目停更两个半月后重新启动的一轮更新。内容包括工程基础翻新、面向 agent 的命令通道、存储格式，以及多实例同步从 Redis 走到"单 owner + 租约 + fencing"的完整过程。

## 仓库里的设计文档

- [ARCHITECTURE.md](https://github.com/SweetRetry/flowpocus/blob/master/ARCHITECTURE.md)。整体架构、数据流和目录结构。
- [ADR 0001，多实例默认单一 owner](https://github.com/SweetRetry/flowpocus/blob/master/docs/adr/0001-single-owner-placement.md)。为什么默认不用 Redis，什么时候应该切回去。
- [Hocuspocus 持久化选 DB 还是 S3](https://github.com/SweetRetry/flowpocus/blob/master/docs/future/hocuspocus-storage.md)。快照大小的实测数据和存储选型的触发条件。
- [AGENTS.md](https://github.com/SweetRetry/flowpocus/blob/master/AGENTS.md)。给 coding agent 的约束，人读也有用。
