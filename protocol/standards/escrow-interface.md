# V2 托管接口参考

当前接口由 [`EscrowVaultV2.sol`](../../contracts/src/v2/EscrowVaultV2.sol) 定义，而非某个可移植的多模式标准。

注册表授权的函数有 `create`、`fund`、`release`、`close` 与 `refund`。仲裁授权的函数有 `freeze` 与 `settle(taskId, workerBps)`。托管状态为 `NONE, FUNDED, FROZEN, SETTLED`。所有金额均为 AZL wei；失败的精确支付可能推迟供收款方领取。

发布者流程：批准清单中的 `escrowVault`，然后调用 `taskRegistry.fund`。不要直接调用保险库。V2 没有托管模式、里程碑、流式支付或小时块。