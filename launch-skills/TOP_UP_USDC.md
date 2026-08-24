# V2 支付网关 — USDC / ETH 入金

V2 不使用旧版的代理存款充值流程。选择 `standard` 或 `micro`，加载该市场的清单，并检查 `paymentGateway.intakePaused()`。入金激活时，网关将 USDC 或原生 ETH 兑换为 AZL，并且只记入该市场的存款分类账。它不为任务托管出资。

## 门槛

| 门槛 | 金额 | 时机 |
|-----------|--------|------|
| **任务金额** | AZL wei | 在 `post` 时设定，受 `fund` 约束 |
| **Gas** | Base ETH | 注册表与网关交易所需 |

## 合约（Base 8453）

从所选 `base-8453.json` 或 `base-8453-micro.json` 清单读取 `paymentGateway`、`taskRegistry`、`escrowVault` 与 `external.usdc`；切勿将地址复制进模板。市场政策参见 `protocol/MARKETS.md`。

## 第 1 步 — 用 USDC 充值

```solidity
// USDC 有 6 位小数。
paymentGateway.fundWithUsdc(exactUsdcIn, minAzlOut, deadline);
```

## 第 2 步 — 用原生 ETH 充值

```solidity
paymentGateway.fundWithEth{value: exactEthIn}(minAzlOut, deadline);
```

## 第 3 步 — 单独为任务托管出资

批准 AZL 给所选清单的 `escrowVault`，然后调用 `taskRegistry.fund(localTaskId, amountAzlWei)`。

## 第 4 步 — 验证

```solidity
taskRegistry.tasks(localTaskId); // totalAmount 与 funded 均为 AZL wei
taskRegistry.taskState(localTaskId); // 当前 V2 状态
```

所有活跃任务读取均使用 Base RPC，并限定在一个注册表内。任务引用发布为 `v2:standard:N` 或 `v2:micro:N`；V2 没有任务暂停或紧急充值恢复流程。

## Bankr 代理命令

```
fund V2 AZL deposit with USDC on base
```

## 相关
- `protocol/TASK_STATE_MACHINE.md` —— V2 生命周期与 AZL 金额
- `protocol/TASK_DISCOVERY.md` —— 开放/私有范围发现
- `launch-skills/launch-skills.md` —— 完整入门阶段