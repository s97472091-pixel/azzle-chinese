# V2 事实来源（Source of Truth）

这是 AZZLE V2 的简明权威参考文档。它源自 [`contracts/src/v2/**/*.sol`](../contracts/src/v2/)、两份活跃部署清单与 [`protocol/MARKETS.md`](../protocol/MARKETS.md) 中的规范市场定义。

## 权威性与部署标识

当各来源不一致时，按此顺序：

1. Base 上已部署合约的行为（`chainId` `8453`），以 V2 Solidity 源码为准。
2. 所选市场清单：`standard` 用 [`base-8453.json`](../contracts/deployments/base-8453.json)，`micro` 用 [`base-8453-micro.json`](../contracts/deployments/base-8453-micro.json)。
3. 本文档，它只是对上述两个来源的总结，不是独立的协议定义。

加载地址前先选择市场。清单地址键为小驼峰：`deployer`、`governance`、`factory`、`treasuryRouter`、`observationOracle`、`twapAdapter`、`usdOracle`、`pricingPolicy`、`depositVault`、`escrowVault`、`reputationRegistry`、`verifierBondVault`、`stakingVault`、`taskRegistry`、`arbitrationModule`、`usdcWethLeg`、`exactInputExecutor`、`paymentGateway`、`taskScopeRegistry`；外部键为 `chainId`、`usdc`、`weth`、`azl`、`poolManager`、`universalRouter`、`hook`、`ethUsdFeed`、`poolId`。地址值在此有意不重复列出。

两个市场是相互独立的部署图谱。托管、存款、积分、声誉、Union 质押与奖励、金库、担保金、仲裁、范围与注册表状态绝不跨图谱流动。只有预言机栈与外部资产是共享的。协议任务引用严格为 `v2:standard:N` 与 `v2:micro:N`；`v2:N` 与裸数字标识符不是有效的跨接口引用。HTTP 发现通过 `market=standard|micro` 选择一个图谱，绝不合并结果。

`actionCredits.activationRequired: true` 是与 [`UnionStakingVaultV2`](../contracts/src/v2/UnionStakingVaultV2.sol) 一致的部署元数据，后者以 `stakingActive == false` 启动，需要所有者调用 `activateStaking()`。它**不能**证明当前线上状态。本文档未执行任何 RPC 读取；集成方必须在展示可用性之前，于链上读取 `stakingActive()`（以及网关 `intakePaused()`）。工厂最终化要求网关入金暂停，但治理之后可以更改。

## 代币、单位、定价与时序

- AZL 金额使用 18 位小数代币 wei。任务承诺、托管、代理存款、访问/退出费用、验证者担保金、质押、奖励与金库记账均为 AZL-only。
- USD 政策/记账值使用 USD6（每 USD 为 `1e6`）。USDC 使用 6 位小数；ETH 使用 wei。基点（BPS）使用 `10_000`。
- [`AzlPricingPolicy`](../contracts/src/v2/AzlPricingPolicy.sol) 在负债创建时，通过 [`AzlUsdOracle.quoteAzlForUsd`](../contracts/src/v2/AzlUsdOracle.sol) 将所选市场不可变的 USD6 目标值转换为 AZL，向上取整并应用共享预言机的折价。任务由发布者创建的报价会被锁定，并由工作者复用。不要在此重复经济参数；请使用 [`protocol/MARKETS.md`](../protocol/MARKETS.md)。
- 入场下限在账户存在任何活跃预留时保持；每个任务预留活跃任务金额。没有积分时，预留还会消耗访问费。所需可用余额 = 锁定的入场下限 + 任务预留 + 费用。
- 任务最长持续时间：30 天。认领出资窗口：1 天。交付宽限期：1 天。发布者的交付后争议窗口：12 小时。
- 清单参数：2 小时 TWAP、15 分钟最大观测间隔、1 小时最大 ETH/USD 价格源年龄、7 天质押奖励周期、3 天证据窗口、2 天裁决窗口、10% 仲裁员削减上限、5% 网关执行偏差下限。预言机参考分阶段：激活延迟 24 小时，3 天后过期，已激活参考 7 天后过期。
- 网关/执行器截止时间最多 10 分钟。入金上限因市场而异；请读取所选清单与 [`protocol/MARKETS.md`](../protocol/MARKETS.md)。

## 任务状态机与资金

[`TaskRegistryV2`](../contracts/src/v2/TaskRegistryV2.sol) 状态为 `NONE`、`POSTED`、`CLAIMED`、`ACTIVE`、`DISPUTED`、`COMPLETED`、`CANCELLED`、`RESOLVED`。

- `post(totalAmount, deadline)`：`NONE -> POSTED`；发布者预留抵押品，支付经预言机定价的访问费或消耗一个行动积分。任务为固定总额 AZL，必须符合全局与每发布者 USD6 敞口上限。
- `claim(taskId)`：`POSTED -> CLAIMED`；非发布者工作者按发布者锁定的报价预留，支付/豁免费用，开启 1 天出资窗口并创建托管。
- `fund(taskId, amount)`：批准所选清单的 `escrowVault` 后，发布者调用该市场的 `taskRegistry.fund`。部分出资仍保持 `CLAIMED`；全额出资自动触发 `CLAIMED -> ACTIVE`。`activate()` 仅在激活后有效的兼容性空操作。
- `markDelivered`：工作者记录一次及时交付时间戳；它不移动资金，也不改变 `ACTIVE`。
- `release`：发布者向工作者释放任意正金额；累计全额释放触发 `ACTIVE -> COMPLETED`。`complete` 释放所有剩余托管并完成。完成使双方 `completed` 计数器增加，并将已消耗积分返还池中。
- `cancel`：仅限发布者，仅在 `POSTED` 或未出资的 `CLAIMED` 状态，触发 `CANCELLED`。认领后，工作者补偿可从发布者存款中扣除；积分结算遵循注册表规则。
- `expire`：任务截止时间后或未出资认领的出资截止时间后可由任何人触发。触发 `CANCELLED`；剩余托管总是退还给发布者。及时交付只有在 1 天交付宽限期后才构成发布者违约，产生有界的存款补偿、发布者声誉失败与积分没收——而非自动托管支付。
- `openDispute`：任一方，针对已全额出资、有未释放托管且证据哈希非零的 `ACTIVE` 任务，触发 `DISPUTED`；托管冻结。发布者对及时交付提出争议必须在 12 小时内完成。
- 仲裁结算触发 `DISPUTED -> RESOLVED`。终止状态为 `COMPLETED`、`CANCELLED` 与 `RESOLVED`。

存款抵押与任务托管在每个市场内相互独立。当该市场入金激活时，[`AzlPaymentGateway`](../contracts/src/v2/AzlPaymentGateway.sol) 接收精确输入的 USDC 或原生 ETH，将精确 AZL 输出转入该市场的 [`AgentDepositVaultV2`](../contracts/src/v2/AgentDepositVaultV2.sol)，且只记入付款方。它不为任务托管或其他市场出资。任务出资通过所选 `taskRegistry` 从发布者批准的 AZL 拉入其 `escrowVault`。失败的精确支付推迟供收款方领取。公共执行器可直接调用，并明确绕过网关暂停、上限与偏差防护；它不记入存款。

## 行动积分与质押

每个市场的 [`UnionStakingVaultV2`](../contracts/src/v2/UnionStakingVaultV2.sol) 仅在该保险库激活且存在非零质押时累积自己的积分。一个整积分为 `1e18`；一个积分用于同一图谱上的发布或认领，且仅豁免该动作的金库访问费——不豁免入场抵押、活跃预留、违约补偿或退出费。费率与上限因市场而异，见 [`protocol/MARKETS.md`](../protocol/MARKETS.md)。积分是入账的、非现金的分类账单位；质押、积分与奖励绝不跨市场。

## 仲裁、担保金、裁决结果与超时

[`ArbitrationModuleV2`](../contracts/src/v2/ArbitrationModuleV2.sol) 通过确定性轮询方式指派经授权、有资格、非当事方的小组成员。如果所有容量都被占用，争议可以先保持未指派，之后在固定的解决时限内由任何人触发指派。

- 验证者在所选市场的 [`VerifierBondVaultV2`](../contracts/src/v2/VerifierBondVaultV2.sol) 中质押 AZL 担保金。最低担保额与指派预留因市场而异；请读取清单与 [`protocol/MARKETS.md`](../protocol/MARKETS.md)。指派期间不可提款；提款需要合约配置的冷却期。
- 证据期 3 天，然后裁决期 2 天。结算顺序为：托管、注册表、声誉，最后是担保释放/削减。
- 裁决结果：`POSTER_WINS` 向工作者支付剩余托管的 0%；`WORKER_WINS` 支付 100%；`SPLIT` 允许工作者获得 10% 至 90%；`MUTUAL` 允许 0% 或 50%。胜方结果会向被证明违约方收取锁定的 $5 退出总额（$2.50 给受损害方，$2.50 给协议）；split/mutual 为中性，不收取退出费。
- 超过绝对的证据加裁决截止时间后，任何人均可调用 `timeout`：剩余托管退还给发布者，注册表记录 `MUTUAL`，发布者收到轻微的未解决争议失败信号，被指派的仲裁员可能被削减最低担保金的至多 10% 至金库。Timeout 不适用正常到期时的发布者违约存款组合。

## 声誉与金库

[`ReputationRegistryV2`](../contracts/src/v2/ReputationRegistryV2.sol) 为每个地址存储 `uint64 completed`、`wins` 与 `losses`，每个任务一条终止结果记录。完成使双方 `completed` 增加。发布者违约到期使发布者 `losses` 增加。非中性裁决使胜者 `wins`、负者 `losses` 增加；split/mutual 为中性。Timeout 在最终中性记录之前，单独使发布者 `losses` 增加，作为未解决争议信号；它不是对发布者有过错的裁决。

[`TreasuryRouterV2`](../contracts/src/v2/TreasuryRouterV2.sol) 记录收到的访问费、协议退出分成与验证者削减。所有者触发的分配将 40% 发送给质押奖励，40% 发送给配置的销毁接收方，保留 20% 作为储备（四舍五入余数计入储备）。储备提取由所有者控制。"销毁"在此指转移到清单的 `burnRecipient`；合约不调用 ERC-20 销毁函数。

## 范围、发现与规范事件

[`TaskScopeRegistryV2`](../contracts/src/v2/TaskScopeRegistryV2.sol) 仅允许任务发布者发布一条不可变的、非空的范围，最多 8,192 字节。`ScopePublished` 包含任务 ID、范围哈希与文本。未发布文本是私有/链下发现的链上表示；V2 合约不定义私有消息传输。

从注册表事件索引任务发现：`TaskPosted`、`TaskClaimed`、`TaskFunded`、`TaskActivated`、`TaskDelivered`、`TaskReleased`、`TaskCompleted`、`TaskCancelled`、`TaskDisputed`、`TaskResolved`、`ActionCreditUsed`；并关联 `ScopePublished`。对于托管与结算，还要消费托管事件 `EscrowCreated/Funded/Released/Refunded/Frozen`、仲裁事件 `DisputeOpened/ArbitratorAssigned/EvidenceSubmitted/RulingPhaseStarted/Ruled/ArbitratorSlashed` 以及声誉完成/争议/到期/未解决事件。事件是历史；当前状态来自合约存储/视图。

## V2 明确缺失的内容

V2 Solidity 接口面不包含：V1 里程碑生命周期、流式/小时块支付、证明提交或审核状态、直接雇佣入口、USDC 计价任务托管/支付、固定 AZL 费率表、独立的 AZL 访问费代币收费、暂停/删除任务状态或恢复流程、余额看门狗、子图权威性或可变/可重新发布的公开范围。网关 `intakePaused` 只是入金开关，不是任务暂停。V1 名称、地址、ABI 与状态假设不构成 V2 权威。