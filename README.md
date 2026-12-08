# Quantumult X 个人优化配置

基于墨鱼自用配置（`V274`）进行的个人向优化，重点解决以下两个常见问题：

## 优化内容

1. **改善微信转圈 / 消息加载卡顿**
   - `[general]` 启用 `udp_drop_list = 443, STUN, QUIC`（需 Quantumult X ≥ 1.5.2），避免 UDP/QUIC 丢包卡死，快速回退至 TCP/HTTPS。
   - `[general]` 将微信核心域名（`weixin.qq.com`、`wx.qq.com`、`wechat.com`、`servicewechat.com`、`tenpay.com`、`qpic.cn` 等）加入 `dns_exclusion_list`，避开 Fake-IP 冲突。
   - `[dns]` 为上述腾讯/微信生态域名指定 `119.29.29.29` 解析。
   - `[filter_remote]` 将 `WeChat.list` 移至广告屏蔽规则 `AdRules` 之前，并在 `[filter_local]` 顶部增加微信直连兜底。

2. **缓解银行 App 提醒「使用 VPN / 代理访问」**
   - `[general]` 将国内主流银行、银联云闪付（`95516.com` / `unionpay.com`）、支付宝及风控验证域名（`tongdun.net`、`geetest.com`）加入 `dns_exclusion_list`。
   - `[filter_local]` 顶部将上述银行、支付及风控域名全部设为 `direct`，防止被 `AdRules` 误杀（如 `behavior.tongdun.net`、`log.geetest.com`、`ads.95516.com`、`adv.ccb.com`）。
   - `[mitm]` 使用 `-` 前缀排除微信及主流银行/支付域名。

> **说明**：对于通过 iOS 底层直接检测系统 `utun` 虚拟网卡的银行 App（如工行、建行生活、邮储、上海银行等部分版本），建议搭配 iOS「快捷指令 -> 自动化」在打开指定银行 App 时自动断开 Quantumult X，关闭时自动重连。

## 使用提醒

- 导入前请保留你原配置文件 `[mitm]` 中的 `passphrase` 和 `p12` 内容，避免重新安装证书。
- 修改后请完全重启一次 Quantumult X（必要时开关一次飞行模式清理 DNS 缓存）。
- `[server_remote]` 中默认仍保留了原配置的 `🐟临时使用` 订阅，建议替换为自己的订阅后将其删除或设为 `enabled=false`。
