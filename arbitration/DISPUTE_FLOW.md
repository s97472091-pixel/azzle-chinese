# V2 争议流程

规范性实现：[`ArbitrationModuleV2.sol`](../contracts/src/v2/ArbitrationModuleV2.sol)。

1. 发布者或工作者在活跃、已全额出资、有未释放价值且证据哈希非零的工作上调用 `TaskRegistryV2.openDispute`。注册表将状态改为 DISPUTED。
2. 仲裁在容量允许时，按轮询（round-robin）方式选择下一个有资格的担保小组成员，记录开启者的证据并冻结托管。当事人不能提名仲裁员。
3. 任一方可在 `evidenceDeadline` 前调用 `submitEvidence`。之后任何人均可调用 `beginRuling`。
4. 被指派的仲裁员在 `rulingDeadline` 前调用 `rule`，裁决可为发布者胜（工作者 0%）、工作者胜（100%）、拆分（10?90%）或双方共识（0% 或 50%）。
5. 结算顺序为：托管拆分、注册表存款/积分结算、声誉记录，最后是担保释放。

如果当时没有小组容量，`assignArbitrator` 在有界指派窗口内可由任何人触发。超过绝对的证据加裁决截止时间后，任何人均可调用 `timeout`：剩余托管退还给发布者，任务以 MUTUAL 结束，发布者收到未解决争议信号，被指派的仲裁员可能在配置上限内被削减担保。

发布者在及时交付后开启争议，必须在其合约的半宽限截止时间内进行。窗口与担保参数请从清单读取。