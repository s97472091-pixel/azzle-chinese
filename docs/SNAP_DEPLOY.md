# azzle.org 上的 Farcaster Snap

生产 URL：**https://azzle.org/snap**

## Vercel 域名设置（浏览器/模拟器 CORS 所必需）

Farcaster 模拟器从浏览器获取 snaps。如果 `azzle.org` 在 Vercel 仪表盘中**域名重定向**到 `www.azzle.org`，则 308 响应没有 CORS 头，模拟器会显示"Network error"。

**修复方式（Vercel → Project → Settings → Domains）：**

1. 同时打开 `azzle.org` 与 `www.azzle.org`。
2. 将**两者**都设为 **Production**（而不是"Redirect to …"）。
3. `vercel.json` 将 apex 路径重定向到 `www`，但 **`/snap` 除外**（正则排除）。

之后，`https://azzle.org/snap` 将直接提供 snap JSON + CORS。

## 验证

```bash
curl -fsS -D - -H "Accept: application/vnd.farcaster.snap+json" "https://azzle.org/snap" -o /dev/null
```

预期返回 `200`、`Content-Type: application/vnd.farcaster.snap+json` 与 `Access-Control-Allow-Origin: *` —— 而不是 `308`。

## 模拟器

使用 `https://azzle.org/snap`（或 `https://www.azzle.org/snap` —— 域名配置好后两者均可用）。