# V2 访问费与退出费

V2 从存款分类账中收取经预言机定价的 AZL；它不收取 USDC，也不收取固定的 AZL 数量。

在发布任务时，`AzlPricingPolicy.quoteTask()` 将该市场不可变的 USD6 目标值转换为 AZL，`AgentDepositVaultV2` 将该报价锁定在该任务上。Standard 目标值为 $5 访问费、$8 活跃预留与 $25 入场下限。Micro 目标值为 $0.50 / $1 / $3。参见 [`MARKETS.md`](MARKETS.md)。发布与认领各收取一次访问费，除非消耗一个可用的行动积分（Action Credit）。

在仲裁裁决中，被证明违约的发布者/工作者会消耗该任务锁定的退出费：standard 为等值 $2.50 的 AZL 给受损害方，等值 $2.50 的 AZL 给金库；micro 为 $0.25 / $0.25。某些取消/到期违约场景也可以将一个锁定的访问费等值转移给受损害的工作者。

行动积分只豁免协议访问收入。它们不豁免入场下限、活跃预留、违约赔偿、任务托管或 gas。参见 [`UNION_STAKING.md`](UNION_STAKING.md)。