# V2 代理（Agent）存款

规范性实现：[`AgentDepositVaultV2.sol`](../contracts/src/v2/AgentDepositVaultV2.sol)。

该保险库是一个 AZL 托管分类账。只有配置好的支付网关才能创建充值记录，而且必须等 AZL 实际到达保险库之后。直接转账代币不会为任何账户记入存款。

`available = deposits - reserved`（可用 = 存款 - 预留）。当账户存在活跃预留时，提款还必须保留该预留周期内锁定的最高入场下限（entry floor）。每个任务都会预留其锁定的活跃任务金额。发布任务时创建报价；认领任务时复用同一报价。

定价政策的 USD6 目标值因市场而异。Standard 使用 $25 入场、$8 活跃预留、$5 访问费与 $2.50 + $2.50 退出分成。Micro 使用 $3 / $1 / $0.50 / $0.25 + $0.25。确切的 AZL 数值随预言机报价变化并向上取整。请读取 `quoteTask()`；切勿硬编码代币数量。参见 [`MARKETS.md`](MARKETS.md)。

失败的精确支付会推迟到 `pendingPayouts`，由收款方显式领取。所有者抢救（rescue）仅限于超出负债的盈余部分。网关充值受激活门控；参见 [`AZL_CUSTODY_V2.md`](AZL_CUSTODY_V2.md)。