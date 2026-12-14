---
name: grdb-data-layer
description: "仅在新增、修改或评审 Swift GRDB 的 Record、表结构、migration、查询、写入、ValueObservation 或仓储分层时使用。纯 SwiftData、UI 和无关缓存问题跳过。"
---

# GRDB 数据层

- schema 只追加 migration，保留全新安装和旧库升级路径。改表、编码或查询时查 [职责与校验](references/storage.md) 对应小节。
- 存储形态、观察粒度及反例见 [模式](references/patterns.md)。按变更验证读写、删除语义和必要的观察行为。
