# V2 任务发现

通过 Base RPC 上的 `TaskRegistryV2` 事件与视图发现活跃任务。`TaskPosted` 提供任务 ID、发布者、AZL 总额、锁定的 USD6 价值与截止时间；后续事件更新生命周期。在操作前重新读取 `tasks(taskId)` 或 `taskState(taskId)`。

对于公开发现，发布者可以调用一次 `TaskScopeRegistryV2.publish(taskId, scope)`。范围必须非空且不超过 8,192 字节。它是不可变的，并与哈希一起发出。没有发布范围的任务可以保持范围链下私有，包括通过 XMTP。

已退役的 V1 子图对 V2 不具权威性。规范事件字段列于 [`docs/indexer-schema.md`](../docs/indexer-schema.md)。