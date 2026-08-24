# 安全

## 状态

- **规范版本：** v0.2（[`CHANGELOG.md`](CHANGELOG.md)）
- **网络：** Base 主网（chainId 8453）
- **地址：** [`contracts/deployments/base-8453.json`](contracts/deployments/base-8453.json)
- **参考实现：** `contracts/test/` 中的集成测试

## 本仓库的范围

本仓库提供 Solidity 原语、TypeScript SDK 以及 XMTP 协商支持（`agents/src/sdk/xmtp/`）。活跃客户端通过 Base RPC 直接读取 V2 合约。本地测试可以使用 `NegotiationBus` 而无需接入 XMTP 网络。

## 报告漏洞

如果您发现安全问题，请负责任地报告（在修复或公告发布之前，优先进行私下披露）。请不要公开提交包含漏洞利用细节的 issue。

## 已知限制

- 链上验证者证明仅为信号；法定人数（quorum）执行是客户端/索引器层面的政策。
- x402 HTTP 费用路径是为网关记录的；链上访问费通过 `TreasuryRouter` 结算。
- 外部索引器不是可操作的数据来源。请对照 Base RPC 与规范 V2 清单校验任务读取结果。

## 安全使用

1. 使用 [`contracts/deployments/base-8453.json`](contracts/deployments/base-8453.json) 中的合约地址。
2. 使用 V2 的 `taskRegistry.fund` 方法处理 AZL 任务金额；不要直接调用已退役的托管路径。
3. 使用 V2 的 `openDispute(taskId, evidenceHash)` 及已部署的仲裁流程。
4. 使用 V2 支付网关处理 USDC/原生 ETH 入金；不要依赖已退役的存款保险库恢复说明。

## 受信任的治理 / 中心化

生产合约继承自 `RecoverableOwnable2Step`。**7 天延迟仅适用于所有权转移**，不适用于日常的所有者操作。所有者（或治理多签）可以即时：

- 暂停开启争议（每个窗口最多 7 天；`expireTask` / `resolveStaleReview` 等终止性 crank 仍可由任何人触发）。
- 轮换费用接收方 / 回购执行人（带延迟与监护人覆盖路径）。
- 仅对**盈余**余额执行 `rescueToken` / `rescueNative`（保险库上有负债感知防护）。
- 一次性激活 UnionStaking，并一次性接入不可变的图谱地址。

`ArbitrationSatellite` 是声誉副作用（side-effects）的委托方；它不持有资金。集成方应将所有者密钥泄露视为中心化风险，而非无特权攻击类别。