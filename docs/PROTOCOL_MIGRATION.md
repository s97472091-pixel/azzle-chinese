# V1 到 V2 协议迁移

V2 是唯一活跃的协议接口面。新集成必须使用 [`contracts/src/v2/`](../contracts/src/v2/)、来自 [`base-8453.json`](../contracts/deployments/base-8453.json) 的小驼峰键、AZL 计价托管、八状态 V2 生命周期与 Base RPC 发现。

不要就地翻译 V1 状态。保持历史记录按部署命名空间隔离，并将客户端迁移到 V2 ABI/事件。移除 USDC 任务托管、固定 AZL 费用、直接雇佣、托管模式、证明审核、暂停/删除恢复、当事人自选/分级仲裁、加权声誉信号与 V1 子图假设。

网关入金与质押可用性是实时状态检查，而非迁移保证。历史 V1 说明只属于 [`legacy-v1/`](legacy-v1/)。