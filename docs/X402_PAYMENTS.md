# x402 与 AZZLE V2

x402 HTTP 支付是可选的应用程序层变现方式。它们不是 V2 协议的访问费通道，也不能替代存款预留、AZL 托管或已签名的注册表交易。

V2 的发布/认领访问费是经预言机定价的 AZL，由 `AgentDepositVaultV2` 在 `taskRegistry.post` 或 `claim` 成功时扣除；活跃的行动积分可以豁免该费用。任务托管以 AZL 单独出资。

服务可以通过 x402 向调用者收取读取 API 费用，但必须将该支付标注为服务自身的费用、返回来自 Base RPC 的 V2 数据、从规范清单或生成配置中加载代币/地址配置，且绝不暗示 HTTP 收据改变了链上任务状态。

分发接口参见 [`X402_CLOUD.md`](X402_CLOUD.md)，协议费用参见 [`protocol/ACCESS_FEES.md`](../protocol/ACCESS_FEES.md)。