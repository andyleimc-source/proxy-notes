# proxy-notes

代理（Clash / VPN）相关的配置问题与解决方案备忘。遇到一个记一个，主要自用，公开分享。

环境：macOS + Clash Verge（mihomo 内核）为主。

## 目录

| 问题 | 文档 |
|------|------|
| 自建独享代理（VPN）完整指南：TMHHost / AWS Lightsail + sing-box + 软路由或客户端直连二选一 | [self-hosted-vpn/](self-hosted-vpn/) |
| 任务卡：购买 Linux VPS 和独享固定 IP，配置与验收自己的 Claude Code | [服务器、固定出口与授权](vps-claude-code/README.md) |
| Apple 地图 Mac 版「路线不可用」——代理把定位/路线请求发到境外 | [apple-maps-route-unavailable.md](apple-maps-route-unavailable.md) |
| 华硕路由器 fancyss 节点全 timeout（DNS 鸡生蛋 + 协议升级）+ Claude Code 远程切节点工具 + AC86U 从零装 VLESS-Reality 透明代理 | [asus-fancyss-router/](asus-fancyss-router/) |
| 订阅流量烧太快（兜底 MATCH,Proxy 黑名单）→ 白名单改造 runbook + Claude Code 终端登录 403 大坑（fake-ip 被 Tailscale MagicDNS 抢答） | [clash-verge-whitelist/](clash-verge-whitelist/) |
| 多机场/多订阅切换：策略组名不匹配（Proxy vs Proxies）校验报错与单订阅 Groups 别名解法 | [clash-verge-multi-profile-group-alias.md](clash-verge-multi-profile-group-alias.md) |
| Claude Code 防封与环境检测全链路避坑：时区无感伪装、DNS 泄露根治与指纹防御 | [claude-code-stealth-and-dns-leak.md](claude-code-stealth-and-dns-leak.md) |
| Clash Verge 升级后只用 TUN：检查实际联网网卡上的残留系统代理 | [clash-verge-tun-vs-system-proxy.md](clash-verge-tun-vs-system-proxy.md) |

## 通用心智

- **地图瓦片能加载但路线/定位失败** → 多半是某个 Apple/服务域名被代理发到了境外后端，把对应域名加 `DIRECT` 直连即可。
- **Clash Verge 改规则不想动订阅** → 用订阅挂着的「rules / merge 覆写」文件加 `prepend`，订阅更新不会被覆盖。
- 改完磁盘上的配置文件后，**必须在 Clash Verge UI 重新选中一次订阅**才会重新合并并重启内核生效（无人值守场景可直接重启 App，效果相同）。
- **浏览器正常、终端 CLI 挂**（如 Claude Code 登录 403）→ 十有八九是终端流量进 TUN 时只剩裸 IP（fake-ip 被 Tailscale MagicDNS 等抢答），`DOMAIN-*` 规则匹配不上掉了兜底。给终端挂 `https_proxy=http://127.0.0.1:7897` 环境变量即解，详见 [clash-verge-whitelist/](clash-verge-whitelist/)。
- **兜底规则用 `MATCH,DIRECT`（白名单）还是 `MATCH,Proxy`（黑名单）** 决定了订阅流量消耗量级：黑名单模式下 Apple 更新、AWS CDN、各种软件后台流量都在偷偷烧代理流量。
- **换新机场/多订阅切换报 `proxy not found` 校验失败** → 全局 Merge 规则写死了某组名（如 `Proxy`），而新机场叫 `Proxies` 或其他。切忌手改原始文件或动全局规则，用该订阅的「Groups 扩展（prepend）」注入一条同名映射即可无缝共存。
