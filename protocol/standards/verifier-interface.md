# V2 担保仲裁员接口参考

V2 不实现验证者注册、证明法定人数、领域、置信度分数或自动释放。当前的担保接口面是 [`VerifierBondVaultV2.sol`](../../contracts/src/v2/VerifierBondVaultV2.sol)：`bond`、`scheduleWithdrawal`、`withdraw`、资格视图，以及仅限仲裁使用的指派/释放/削减方法。

验证可能以链下应用策略的形式存在。它绝不能表现为 V2 合约强制执行的机制。参见[担保规范](../../arbitration/VERIFIER_SPEC.md)。