# V2 仲裁活性

V2 没有分级升级机制。争议会从经过筛选的担保小组中获得确定性的轮询（round-robin）指派。如果开放争议时所有成员均无容量，任何人在剩余的有界裁决时间内均可调用 `assignArbitrator`。如果到绝对截止时间仍无裁决，任何人均可调用 `timeout`。

参见 [`DISPUTE_FLOW.md`](DISPUTE_FLOW.md)。V1 分级规则仅具历史意义。