# AZZLE 市场

AZZLE 协议 V2 是 [`contracts/src/v2/`](../contracts/src/v2/) 中同一套 Solidity 接口面。**市场（Markets）** 是该接口面在 Base 上分别部署的独立图谱。请不要把 micro 称为"V2.1"或"V3"。

| 市场 | 清单 | 任务 ID | USD 发布下限（折价报价） |
| --- | --- | --- | --- |
| `standard` | [`contracts/deployments/base-8453.json`](../contracts/deployments/base-8453.json) | `v2:standard:N` | $45 |
| `micro` | [`contracts/deployments/base-8453-micro.json`](../contracts/deployments/base-8453-micro.json) | `v2:micro:N` | $5 |

无范围的 `v2:N` ID 是非法引用。

## 共享 vs 隔离

两个市场读取**相同**的实时 `observationOracle`、`twapAdapter` 与 `usdOracle`（20% 折价、TWAP、`rollReference`）。如果 TWAP 过期，两者都会自动失败关闭（fail closed）。共享外部资产：AZL、USDC、WETH、流动性池、ETH/USD 价格源。

不共享的内容：存款保险库、注册表、托管、网关、质押、金库、声誉、担保金、仲裁、范围、执行器/交易腿。积分（credits）、声誉与托管**绝不**跨市场流动。每个 Union 保险库的 `setRegistry` 是一次性的，因此站点质押需要两次 `stake()` 调用。

## 政策旋钮

Standard（当前线上，未更改）：$25 入场 / $8 活跃 / $5 访问 / $2.50+$2.50 退出；最大任务与全球账簿 $10,000；网关上限 $500 USDC / 10 ETH；积分上限 600k，每 100M AZL / 30 天 1 积分；验证者担保金 10k AZL。

Micro：$3 入场 / $1 活跃 / $0.50 访问 / $0.25+$0.25 退出；最大任务 $50；全球账簿 $2,500（发布者上限 20% → $500）；网关上限约 $100 USDC / 0.05 ETH；积分上限 6M，每 10M AZL / 30 天 1 积分；验证者担保金 1k AZL（对 $50 级争议可削减 10%）。站点下限是 `quoteUsdForAzl(deposits) >= 5e6`，而不是"发送 $5 USDC"。

## 集成

- `AzzleV2Client(loadMarketManifest(market), rpcUrl)`，`market` 默认为 `standard`。
- HTTP 任务发现接受 `?market=standard|micro`，且绝不合并列表。
- 发布配额按 `market + address` 键控。
- 除非指定 micro 市场，否则 Bankr/x402 保持在 standard。
- Micro 部署注入实时预言机地址；不会重新部署 TWAP。

参见 [`AGENTS.md`](../AGENTS.md) 与 [`MASTERSKILL.md`](../MASTERSKILL.md)。