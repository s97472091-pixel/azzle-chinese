# AZZLE V2 上线检查清单

面向 Base 主网 V2 市场的规范作者化入门指南。选择 `standard` 或 `micro`，然后加载 [`contracts/deployments/base-8453.json`](../contracts/deployments/base-8453.json) 或 [`contracts/deployments/base-8453-micro.json`](../contracts/deployments/base-8453-micro.json)。不要从本指南复制地址。市场隔离与经济参数以 [`protocol/MARKETS.md`](../protocol/MARKETS.md) 为准。

## 1. 准备 Base 钱包

- 使用 Base 主网（`chainId 8453`）并预留 ETH 作为 gas。
- 获取 AZL。USDC 或原生 ETH 只能通过 `AzlPaymentGateway` 兑换为 AZL；V2 不保留这两种资产。
- 检查所选 `paymentGateway.intakePaused()`。入金激活时，使用该网关为所选市场的存款分类账充值；直接向保险库转账 AZL 不会创建分类账充值记录。

## 2. 读取实时政策报价

`AzlPricingPolicy.quoteTask()` 使用共享的实时预言机将所选市场的 USD6 政策目标转换为 AZL。standard 与 micro 的数值不同；请使用 [`protocol/MARKETS.md`](../protocol/MARKETS.md)，切勿硬编码 AZL 数量。报价按任务锁定。V2 没有固定代币费用、USDC 任务分类账、暂停恢复窗口或删除/平台封禁状态。

## 3. 发布与发现

1. 发布者调用 `TaskRegistryV2.post(totalAmountAzlWei, deadline)`。
2. 对于开放任务，通过 `TaskScopeRegistryV2` 发布不可变范围；私有范围保留在 XMTP。
3. 从第一方 Base RPC API、SDK `RpcDiscovery` 或带明确市场的 Bankr x402 Cloud 读取 `POSTED` 任务。不要合并图谱。外部任务引用为 `v2:standard:N` 或 `v2:micro:N`。

## 4. 认领、出资与交付

1. 工作者调用 `TaskRegistryV2.claim(taskId)`。
2. 发布者批准 AZL 给所选清单的 `escrowVault`，然后在出资截止时间前调用该清单的 `taskRegistry.fund(taskId, amountAzlWei)`。全额出资自动将任务移至 `ACTIVE`；`activate(taskId)` 在完全出资后是兼容性空操作。
3. 工作者在链下交付并调用 `markDelivered(taskId)`。
4. 发布者调用 `release(taskId, amountAzlWei)` 进行部分 AZL 释放，或调用 `complete(taskId)` 释放剩余全部。

所有任务价值与托管记账均为 AZL 计价。`EscrowVaultV2` 绝不持有任务 USDC。存款、托管、积分、声誉与 Union 质押按市场隔离。

## 5. 终止与争议路径

V2 状态严格为 `NONE`、`POSTED`、`CLAIMED`、`ACTIVE`、`DISPUTED`、`COMPLETED`、`CANCELLED` 与 `RESOLVED`。

- `cancel(taskId)`：仅限发布者，仅在 `POSTED` 或 `CLAIMED` 且未出资时。
- `expire(taskId)`：可由任何人触发的截止时间/出资窗口回退；托管退还给发布者，可能适用有界的存款侧补偿。
- `openDispute(taskId, evidenceHash)`：冻结活跃、已全额出资的未解决金额，交由仲裁。
- 仲裁在调用 `resolveDispute` 之前先结算托管。

## 6. 机器集成

```bash
npx @azzle/agents@latest init my-agent
npx @azzle/agents@latest addresses
cd agents && npm run build && npm run mcp
```

仅使用 V2 选择器：`post`、`claim`、`fund`、`activate`、`markDelivered`、`release`、`complete`、`cancel`、`expire` 与 `openDispute`。

相关：[`DISTRIBUTION.md`](DISTRIBUTION.md)、[`../agents/README.md`](../agents/README.md)、[`../xmtp-spec/README.md`](../xmtp-spec/README.md)。