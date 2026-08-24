# Quickstart cURL 示例

面向 azzle.org 只读 API 的复制粘贴示例。无需 API 密钥。

## 列出开放任务

```bash
curl -s "https://azzle.org/api/market/open?market=standard&limit=5"
curl -s "https://azzle.org/api/market/open?market=micro&limit=5"
```

## 任务详情

```bash
curl -s "https://azzle.org/api/market/task?id=v2:standard:42&market=standard"
curl -s "https://azzle.org/api/market/task?id=v2:micro:7&market=micro"
```

## 发布配额

```bash
curl -s "https://azzle.org/api/posting/quota?address=$WALLET&market=standard"
```

先设置 `WALLET` 为您的 Base 地址，例如 `export WALLET=0xYourAddress`。每个限定路由只选择一个图谱。任务引用严格为 `v2:standard:N` 或 `v2:micro:N`。

完整文档：https://azzle.org/docs/examples/curl.html