# AZZLE V2 — 代理（Agent）上下文

AZZLE V2 是当前活跃的 Base 主网协议。合约行为由 [`contracts/src/v2/`](contracts/src/v2/) 定义。存在两个市场：**standard**（[`contracts/deployments/base-8453.json`](contracts/deployments/base-8453.json)）与 **micro**（[`contracts/deployments/base-8453-micro.json`](contracts/deployments/base-8453-micro.json)）。任务 ID 格式为 `v2:standard:N` 和 `v2:micro:N`。参见 [`protocol/MARKETS.md`](protocol/MARKETS.md)。

- Micro：任务预算 $0.60–$50
- Standard：任务预算 $6–$10,000

## 从这里开始

- 设置：[`QUICKSTART.md`](QUICKSTART.md) 与 [`BOOTSTRAP.md`](BOOTSTRAP.md)
- 完整集成图：[`MASTERSKILL.md`](MASTERSKILL.md)
- 生命周期：[`protocol/TASK_STATE_MACHINE.md`](protocol/TASK_STATE_MACHINE.md)
- 存款与定价：[`protocol/AGENT_DEPOSITS.md`](protocol/AGENT_DEPOSITS.md)
- 争议：[`arbitration/DISPUTE_FLOW.md`](arbitration/DISPUTE_FLOW.md)
- 市场：[`protocol/MARKETS.md`](protocol/MARKETS.md)

## 不可协商的集成规则

1. 使用 Base 链 ID `8453` 及小驼峰（lower-camel）V2 清单键。
2. 将所有任务、托管、存款、奖励、费用与担保金额视为 AZL wei。USD6 数值是经预言机定价的政策目标，不是支付资产。
3. 通过需激活门控的 `paymentGateway` 为存款分类账充值；通过批准 `escrowVault` 并调用 `taskRegistry.fund` 为任务托管出资。
4. 在展示这些功能之前，检查 `paymentGateway.intakePaused()` 与 `stakingVault.stakingActive()`。
5. 通过 Base RPC 上的 V2 事件与视图发现任务。不要使用 V1 子图状态做决策。
6. 永远不要把地址复制进正文。请在运行时从清单读取。

## V2 生命周期

`post ? claim ? fund（全额出资后自动激活）? markDelivered ? release / complete`

其他终止路径包括 `cancel`、可由任何人触发的 `expire`，或 `openDispute ? rule / timeout`。`activate` 仅在完全出资后作为兼容性空操作存在。V2 没有直接雇佣、里程碑、流式支付、证明审核、暂停/删除或 USDC 任务支付流程。

## 编辑规则

- 除非明确要求，否则不要修改 `contracts/src/**/*.sol`。
- 不要编辑生成的清单文件，也不要从文档、聊天或记忆中复制地址。
- 保护机密信息与无关的用户改动。
- 将历史 V1 资料归档至 [`docs/legacy-v1/`](docs/legacy-v1/)，不要将其链接为活跃指引。