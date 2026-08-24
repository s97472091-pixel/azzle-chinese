# Bankr x402 Cloud 与 AZZLE V2

Bankr x402 Cloud 是一个可选的付费分发层，用于任务与声誉读取。它不是协议托管、访问费替代品或交易签名者。

处理器必须选择 `standard` 或 `micro`，加载该市场的清单，并通过 Base RPC 读取其 V2 图谱。它们必须返回严格的 `v2:standard:N` 或 `v2:micro:N` 标识符，加上 `market` 与 `registryAddress`，且绝不能合并图谱或混入已退役的子图数据。仅在未提供市场时，standard 才是默认值。单次调用价格与代币配置属于服务配置；活跃文档不复制代币或合约地址。成功的 x402 支付是付给服务运营商的费用，不会发布、认领、出资、交付、释放或解决任务。

源码与部署说明位于 [`agents/x402-cloud/`](../agents/x402-cloud/README.md)。市场隔离与经济参数以 [`protocol/MARKETS.md`](../protocol/MARKETS.md) 为准。