# V2 RPC 索引器 schema

源地址只能来自市场清单：[`contracts/deployments/base-8453.json`](../contracts/deployments/base-8453.json)（standard）或 [`contracts/deployments/base-8453-micro.json`](../contracts/deployments/base-8453-micro.json)（micro）。从清单部署区块开始索引，以 **链 ID + 注册表 + 任务 ID** 为实体键，并将链上读取视为权威。外部任务 ID 为 `v2:standard:N` 或 `v2:micro:N`。

## 任务事件

`TaskPosted(taskId, poster, totalAmount, amountUsd6, deadline)`、`TaskClaimed`、`TaskFunded`、`TaskActivated`、`TaskDelivered`、`TaskReleased`、`TaskCompleted`、`TaskCancelled`、`TaskDisputed`、`TaskResolved` 与 `ActionCreditUsed`。

存储发布者、工作者、AZL 总额/已出资/已释放、声明的与已出资的 USD6 基准、截止时间、出资截止时间、交付时间、状态、决议与交易坐标。与 `tasks`、`taskState` 及决议映射对账。

## 相关事件

- 范围：`ScopePublished(taskId, scopeHash, scope)`。
- 托管：创建、出资、释放、退款、冻结、延迟/已领取支付。
- 存款：记入、提取、预留/释放、访问/退出扣款、延迟/已领取支付。
- 仲裁：争议开启、指派、证据、裁决阶段、裁决、削减。
- 声誉：完成、争议、发布者到期、未解决争议。
- 质押：激活、质押/解除质押、奖励、积分。

派生的开放任务查询应仅包含当前 POSTED 状态，并在写入前重新验证截止时间与状态。V1 子图实体与事件签名不得合并进本 schema。