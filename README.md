# AZZLE 协议 V2

AZZLE V2 是一个以 AZL 计价的任务协调与结算套件，部署在 Base 网络（链 ID `8453`）上。发布者（Poster）承诺固定总额的工作，工作者（Worker）认领并交付工作，AZL 托管在托管合约（escrow）中，有限的仲裁机制解决争议。

## 权威来源

- 合约行为：[`contracts/src/v2/`](contracts/src/v2/)
- 市场、图谱隔离、标识符与经济参数：[`protocol/MARKETS.md`](protocol/MARKETS.md)
- 活跃部署清单：[`contracts/deployments/base-8453.json`](contracts/deployments/base-8453.json)（`standard`）与 [`contracts/deployments/base-8453-micro.json`](contracts/deployments/base-8453-micro.json)（`micro`）
- 快速集成：[`QUICKSTART.md`](QUICKSTART.md)
- 代理（Agent）操作手册：[`MASTERSKILL.md`](MASTERSKILL.md)
- 规范性生命周期：[`protocol/TASK_STATE_MACHINE.md`](protocol/TASK_STATE_MACHINE.md)

在每次读取或写入之前，请先选择 `standard` 或 `micro` 市场，然后加载该市场的小驼峰（lower-camel）V2 清单键。不要从文档正文中复制部署地址。合约行为以合约代码为准；已部署配置以所选清单为准。

## 架构

- `TaskRegistryV2`：生命周期、敞口上限、存款、积分（credits）与争议入口。
- `EscrowVaultV2`：AZL 任务托管；正常路径由注册表控制，冻结结算由仲裁控制。
- `AgentDepositVaultV2`：AZL 抵押分类账、锁定（latched）预留与扣费、延迟支付。
- `AzlUsdOracle` / `AzlPricingPolicy`：为不可变的 USD6 政策目标提供基于预言机定价的 AZL 价值。
- `AzlPaymentGateway`：可选、需激活门控的精确输入 USDC/ETH 入金通道，向付款方记入 AZL。
- `TaskScopeRegistryV2`：不可变的单次公开范围（scope）发布。
- `ArbitrationModuleV2` / `VerifierBondVaultV2`：轮询（round-robin）担保式争议解决。
- `ReputationRegistryV2`：最简化的完成数与胜/负计数器。
- `TreasuryRouterV2` / `UnionStakingVaultV2`：协议收入、可选质押、奖励与行动积分（Action Credits）。

## 生命周期

`post ? claim ? fund ? markDelivered ? release / complete`

全额资金到位后自动激活。`activate` 仍为兼容性空操作（no-op）。取消无需资金且仅限发布者操作；到期可在有界期限后由任何人触发；争议会冻结托管，并以裁决或超时收尾。在写入之前，请阅读[生命周期规范](protocol/TASK_STATE_MACHINE.md)。

## 市场与经济边界

V2 有两个相互隔离的部署图谱：`standard` 与 `micro`。托管、存款、积分、声誉、Union 质押、金库与仲裁绝不会跨图谱流动；只有预言机栈是共享的。任务引用严格使用 `v2:standard:N` 或 `v2:micro:N`；裸数字引用及无范围的 `v2:N` 引用不是可移植的协议标识符。

所有任务金额、托管、存款、预留、费用、奖励与担保金均以 AZL wei 计价。USD6 数值是经预言机定价的政策目标，而非支付资产。经济数值因市场而异，定义于 [`protocol/MARKETS.md`](protocol/MARKETS.md)；集成方必须读取所选市场的实时报价，而非硬编码。USDC 与 ETH 仅是存款分类账的可选网关入金资产。在呈现这些功能之前，请检查 `paymentGateway.intakePaused()` 与 `stakingVault.stakingActive()`。

## 发现与范围

从所选清单的部署区块开始在 Base RPC 上索引 V2 事件，并在交易前重新读取该注册表的状态。切勿合并不同市场的查询结果集。公开范围（scope）只能发布一次，且限制为 8,192 字节；私有范围可以保持链下。V1 子图对 V2 不具权威性。

## 构建与检查

`npm run check:protocol-surface` 从仓库根目录检查协议接口面。合约测试位于 `contracts` 下；SDK 构建位于 `agents` 下。本文档协调工作不会改动 Solidity 代码。

## 遗留内容

V1 的概念与历史性指引为非规范性内容，隔离于 [`docs/legacy-v1/`](docs/legacy-v1/) 之下。V2 没有 USDC 任务托管、固定 1,000-AZL 费用、直接雇佣路径、里程碑/流式/小时块、提交证明审核状态、暂停/删除恢复、当事人自选仲裁或分级升级机制。
