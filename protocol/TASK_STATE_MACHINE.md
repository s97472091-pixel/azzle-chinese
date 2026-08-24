# V2 任务状态机

规范性实现：[`TaskRegistryV2.sol`](../contracts/src/v2/TaskRegistryV2.sol)。

## 状态

`NONE ? POSTED ? CLAIMED ? ACTIVE ? COMPLETED`

分支：`POSTED/CLAIMED ? CANCELLED`；任何非终止、未争议状态的到期 ? `CANCELLED`；`ACTIVE ? DISPUTED ? RESOLVED`。

## 转换

- `post(totalAmount, deadline)`：AZL 金额必须非零；截止时间需在未来 30 天内；锁定 USD 敞口与发布者的存款报价。
- `claim(taskId)`：需要不同钱包、任务已发布且未过期；锁定同一任务报价，并开启一天的出资窗口。
- `fund(taskId, amount)`：仅限发布者；允许部分出资；全额出资自动激活。需要向托管保险库授予 AZL 授权额度，并满足全局/每发布者敞口上限。
- `activate(taskId)`：兼容性空操作，要求任务已激活且已全额出资。
- `markDelivered(taskId)`：仅限工作者，只能调用一次，要求任务已全额出资且在截止时间前。仅记录时间。
- `release(taskId, amount)`：仅限发布者；向工作者付款，全额释放时自动完成。
- `complete(taskId)`：仅限发布者；释放所有剩余托管并完成。
- `cancel(taskId)`：仅限发布者，且仅在 POSTED 或 CLAIMED 且未出资时。
- `expire(taskId)`：截止时间或出资窗口到期后可由任何人触发。剩余托管退还给发布者。及时交付后有一天的宽限期，宽限期满才会触发发布者违约后果。
- `openDispute(taskId, evidenceHash)`：仅限当事方；要求任务活跃、已全额出资、有未释放价值且证据哈希非零。发布者在及时交付后，有一天的交付宽限期一半的时间可以开启争议。

终止状态不可重新开启。完整后果在[存款](AGENT_DEPOSITS.md)与[仲裁](../arbitration/DISPUTE_FLOW.md)中规定。