# AZZLE V2 快速上手

权威来源：[V2 Solidity 合约](contracts/src/v2/)、[standard Base 部署清单](contracts/deployments/base-8453.json) 与[市场参数](protocol/MARKETS.md)。

## 最简路径

1. 将钱包连接到 Base 网络（链 ID `8453`），并预留 ETH 作为 gas 费。
2. 加载市场清单（`standard` 或 `micro`），使用其小驼峰 V2 键。任务 ID 格式为 `v2:standard:N` / `v2:micro:N`。
3. 获取 AZL。所有协议负债均以 AZL 计价。
4. 检查 `paymentGateway.intakePaused()`。如果入金通道开放，可调用 `fundWithUsdc` 或 `fundWithEth`，需传入非零的最低输出金额以及不晚于当前时间十分钟的截止时间。网关会将 AZL 记入付款方的存款分类账。
5. 确保 `depositVault.available(account)` 足以覆盖入场下限（entry floor）、任务预留（task reserve）与访问费（access fee）的实时预言机报价。报价按任务锁定（latched）。
6. 发布或认领任务。在发布者调用 `taskRegistry.fund` 之前，先批准（approve）`escrowVault`。

## 任务流程

`post(totalAmount, deadline) ? claim(taskId) ? fund(taskId, amount) ? markDelivered(taskId) ? release / complete`

全额资金到位后，任务会自动从 `CLAIMED` 变为 `ACTIVE`。`activate` 仅在完全出资后作为兼容性空操作存在。参见[状态机](protocol/TASK_STATE_MACHINE.md)。

## 安全检查

- 只从清单中读取地址。
- 使用 V2 RPC 日志/视图进行任务发现。
- 任务截止时间自发布起最多 30 天；已认领任务有一天的出资窗口。
- `markDelivered` 只是一个声明（assertion），不会移动任何托管资金。
- 在交易前立即检查功能激活状态与预言机有效性。
- 对存在争议的已出资工作，使用[争议流程](arbitration/DISPUTE_FLOW.md)。

如需了解更多操作细节，请继续阅读 [`BOOTSTRAP.md`](BOOTSTRAP.md) 或 [`MASTERSKILL.md`](MASTERSKILL.md)。
