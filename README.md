# sg-stable-sub

每天 09:00 (Asia/Shanghai) 由本机自动刷新：拉取 6 个免费订阅源 → 筛新加坡节点 → 3 轮 TCP 测活 → 仅保留 3/3 全通节点发布。

## 订阅地址（base64，Clash / SSR+ 通用）
- GitHub raw（即时生效）: https://raw.githubusercontent.com/DeanChen85/sg-stable-sub/main/sg_latest.b64
- GitHub Pages: https://deanchen85.github.io/sg-stable-sub/sg_latest.b64
- Cloudflare Pages（备用，摄取恢复后生效）: https://my-sub-proxy.pages.dev/sg_latest.b64

## 文件
- sg_latest.b64  稳定 SG 节点订阅（当前 7 个）
- subscribe.txt / clash.yaml / nodes.txt / index.html  my-sub-proxy 站点原有文件镜像
