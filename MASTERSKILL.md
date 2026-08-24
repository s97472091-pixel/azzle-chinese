# AZZLE V2 集成参考

这是一份简明代理（Agent）操作手册。Solidity 合约与部署清单仍然是最权威的来源。

## 权威来源

- 行为定义：[`contracts/src/v2/`](contracts/src/v2/)
- 地址与已部署参数：[`contracts/deployments/base-8453.json`](contracts/deployments/base-8453.json)（standard）与 [`contracts/deployments/base-8453-micro.json`](contracts/deployments/base-8453-micro.json)（micro）
- 市场：[`protocol/MARKETS.md`](protocol/MARKETS.md)
- SDK：[`agents/src/sdk/client-v2.ts`](agents/src/sdk/client-v2.ts)
- 生命周期：[`protocol/TASK_STATE_MACHINE.md`](protocol/TASK_STATE_MACHINE.md)
- 托管与政策：[`protocol/AZL_CUSTODY_V2.md`](protocol/AZL_CUSTODY_V2.md)
- 争议：[`arbitration/DISPUTE_FLOW.md`](arbitration/DISPUTE_FLOW.md)
- 索引：[`docs/indexer-schema.md`](docs/indexer-schema.md)

## 系统模型

V2 使用固定总额的 AZL 任务。`TaskRegistryV2` 控制生命周期；`EscrowVaultV2` 持有任务资金；`AgentDepositVaultV2` 持有抵押品并收取费用；定价政策（pricing policy）在负债创建时将不可变的 USD6 目标值转换为经预言机定价的 AZL。可选网关将精确数量的 USDC 或 ETH 兑换为 AZL，并且只记入付款方账户。公开范围只能写入一次。

## 生命周期不变量

- 状态：`NONE, POSTED, CLAIMED, ACTIVE, DISPUTED, COMPLETED, CANCELLED, RESOLVED`。
- 任务最长持续时间：30 天。认领后的出资窗口：一天。
- 全额出资自动激活。`activate` 是兼容性空操作。
- 交付（delivery）是一个链上时间戳声明（assertion），既不是证明，也不是付款。
- 允许部分释放；释放全部资金即完成任务。`complete` 释放所有剩余托管。
- 到期总是将剩余托管退还给发布者；有界的存款/声誉/积分后果用于处理违约。
- 争议会冻结托管。仲裁先结算托管资金，然后注册表再最终确定存款与声誉。

## 经济参数

政策目标是与市场相关的 USD6 值，转换为 AZL 并锁定；不存在固定的 AZL 费用。Standard 市场使用 $25 入场、$8 活跃预留、$5 访问费与 $2.50/$2.50 退出。Micro 市场使用 $3 / $1 / $0.50 / $0.25/$0.25。参见 [`protocol/MARKETS.md`](protocol/MARKETS.md)。行动积分（Action Credits）在激活且可用时，仅可豁免一次发布/认领的访问费。

## 仲裁

预先筛选的仲裁员名单按轮询（round-robin）方式在符合条件的 AZL 担保成员中分配。证据期与裁决期来自清单配置。裁决结果为：发布者胜、工作者胜、拆分（split）或双方共识（mutual）。超时（timeout）可由任何人触发，将剩余托管退还给发布者，记录一个未解决争议信号，并可能在配置上限内削减被指派仲裁员的担保金。

## 声誉

链上分类账追踪完成任务数与争议胜/负数。拆分与共识裁决为中性。发布者在及时交付后违约会记录一次失败。仲裁超时在最终中性记录之前会记录一个轻微的发布者失败信号。不要编造加权分数或验证者证明。

## 可用性门控

在使用前立即读取 `paymentGateway.intakePaused`、`stakingVault.stakingActive`、预言机有效性以及实时余额。不要因为某个已部署地址存在，就把它描述为一个活跃功能。

## 已移除的 V1 概念

V2 没有 USDC 任务托管、固定 1,000-AZL 费用、直接雇佣、里程碑、流式支付、小时块、提交证明/审核状态、当事人自选仲裁员、仲裁员声誉分级、暂停/删除恢复或 V1 子图权威性。历史描述仅存在于 [`docs/legacy-v1/`](docs/legacy-v1/) 中。