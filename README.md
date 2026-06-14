# MihomoTUN (TUN 模式通用配置)

[🔙 返回上一级](../README.md)

> 🚀 专为 TUN 模式优化的 Mihomo (Clash Meta) 配置，提供基础版和国内增强优化版两个版本。

## ⚔️ 配置横向对比

| 特性 | `MihomoTUN.yaml` | `MihomoTUN-Optimized.yaml` |
| :--- | :--- | :--- |
| **大小** | ~18 KB | ~22 KB |
| **混合端口** | 7893 | 7893 |
| **面板地址** | 127.0.0.1:9090 | 127.0.0.1:9090 |
| **运行模式** | rule | rule |
| **TUN** | ✅ 开启 | ✅ 开启 |
| **TUN Stack** | mixed | mixed |
| **IPv6** | ❌ 关闭 | ✅ 开启 |
| **策略组** | **56** | **56** |
| **规则数** | 45 | 68 |
| **规则集** | 41 | 42 |
| **进程级规则** | 无 | 21 条（微信/支付宝/抖音等） |
| **LocationDKS** | ❌ | ✅ 抖音/快手/小红书直连 |
| **QUIC 策略** | 全量阻断 | 仅阻断非 CN 的 QUIC |
| **直连节点** | 单一 DIRECT | IPv4优先 / IPv6优先 / 双栈 |
| **NTP 同步** | ❌ | ✅ |
| **国内 DNS 优化** | 基础 | 深度优化 |

---

## 📄 配置详情

### MihomoTUN.yaml — 基础版

> 标准 TUN 配置，适合大多数用户直接使用。

- **路径**: `MihomoTUN.yaml` | **大小**: ~18 KB
- **模式**: rule | **TUN**: ✅ | **IPv6**: ❌

<details>
<summary>🔍 策略组 (56 个)</summary>

| 名称 | 类型 | 说明 |
| :--- | :--- | :--- |
| 默认代理 | `select` | 主出口，可选各地区策略 |
| 故障转移 | `fallback` | 自动故障切换 |
| 国外流量 | `select` | 通用国外流量 |
| 国内流量 | `select` | 国内流量，默认直连 |
| 兜底流量 | `select` | 未匹配规则的兜底 |
| 网络测试 | `select` | Speedtest 等测速工具 |
| 抖快书定位 | `select` | 抖音/快手/小红书 |
| Emby服 | `select` | Emby 媒体服务 |
| 油管视频 | `select` | YouTube |
| 奈飞视频 | `select` | Netflix |
| 迪士尼+ | `select` | Disney+ |
| 国际媒体 | `select` | 其他国际流媒体 |
| Spotify | `select` | Spotify 音乐 |
| TikTok | `select` | TikTok 短视频 |
| 电报消息 | `select` | Telegram |
| 推特社交 | `select` | Twitter/X |
| 社交平台 | `select` | 其他社交平台 |
| 新闻媒体 | `select` | 国际新闻 |
| 人工智能 | `select` | ChatGPT/Claude 等 AI 服务 |
| 货币平台 | `select` | 加密货币相关 |
| 游戏平台 | `select` | Steam/Epic 等 |
| Github | `select` | GitHub |
| 微软服务 | `select` | Microsoft 全家桶 |
| 谷歌服务 | `select` | Google 全家桶 |
| 苹果服务 | `select` | Apple 服务 |
| 香港策略 | `select` | 自动/均衡-散列/均衡-轮询 |
| 台湾策略 | `select` | 自动/均衡-散列/均衡-轮询 |
| 狮城策略 | `select` | 自动/均衡-散列/均衡-轮询 |
| 日本策略 | `select` | 自动/均衡-散列/均衡-轮询 |
| 韩国策略 | `select` | 自动/均衡-散列/均衡-轮询 |
| 美国策略 | `select` | 自动/均衡-散列/均衡-轮询 |
| 欧盟策略 | `select` | 自动/均衡-散列/均衡-轮询 |
| 冷门自选 | `select` | 冷门地区节点 |
| 全球手动 | `select` | 手动选择任意节点 |
| 各地区自动 | `url-test` | 自动测速选优 |
| 各地区均衡-散列 | `load-balance` | 一致性哈希负载 |
| 各地区均衡-轮询 | `load-balance` | 轮询负载 |

</details>

---

### MihomoTUN-Optimized.yaml — 国内增强优化版 ⭐推荐

> 在基础版上针对**国内网站/应用访问体验**做了深度优化，特别适合日常使用国内 App（小红书、抖音、微信、淘宝等）的用户。

- **路径**: `MihomoTUN-Optimized.yaml` | **大小**: ~22 KB
- **模式**: rule | **TUN**: ✅ | **IPv6**: ✅

<details>
<summary>🚀 相比基础版的 7 项优化</summary>

#### 1. DNS 国内域名走国内 DoH

国内域名（`China`、`Direct`、`Private`、`AppleCN`、`LocationDKS` 规则集）全部绑定阿里 DNS 和腾讯 DoH 解析，确保 CDN 命中距离最近的节点，不会因为走了国外 DNS 而返回海外 CDN 节点。

```yaml
nameserver-policy:
  "rule-set:Direct,Private,China,AppleCN,LocationDKS":
    - "https://dns.alidns.com/dns-query"
    - "https://doh.pub/dns-query"
```

#### 2. fake-ip-filter 扩大覆盖

将 `rule-set:China`、`rule-set:Direct`、`rule-set:Private`、`rule-set:LocationDKS` 全部加入 fake-ip-filter，确保国内应用拿到真实 IP 而非 198.18.x.x 假 IP，避免 CDN 调度和地理风控异常。

#### 3. LocationDKS 规则集 + 抖快书定位

新增 `LocationDKS` 域名规则集，专门覆盖抖音、快手、小红书的域名，路由到"抖快书定位"策略组（默认直连），确保这些高频国内 App 不会走代理。

#### 4. QUIC 阻断排除国内 IP

```yaml
- AND,((DST-PORT,443),(NETWORK,UDP),(NOT,((GEOIP,CN,no-resolve)))),REJECT
```

只阻断非中国 IP 的 QUIC 流量，国内 App（抖音、小红书、B站等）的 QUIC 加速通道不受影响，视频/图片加载体验更好。

#### 5. 进程级规则兜底

新增 21 条 `PROCESS-NAME` 规则，覆盖以下国内高频 App，即使域名规则未覆盖也能正确走直连：

| 应用 | 进程名 |
| :--- | :--- |
| 微信 | `com.tencent.mm`, `WeChat` |
| 支付宝 | `com.eg.android.AlipayGphone`, `Alipay` |
| 抖音 | `com.ss.android.ugc.aweme` |
| 小红书 | `com.xingin.xhs`, `com.xingin.xiaohongshu` |
| 快手 | `com.smile.gifmaker`, `com.kuaishou.nebula` |
| 淘宝/京东/拼多多 | `com.taobao.taobao`, `com.jingdong.app.mall`, `com.xunmeng.pinduoduo` |
| 美团/饿了么 | `com.sankuai.meituan`, `me.ele` |
| 高德/百度地图 | `com.autonavi.minimap`, `com.baidu.BaiduMap` |
| 哔哩哔哩 | `tv.danmaku.bili`, `com.bilibili.app.in` |
| 网易云/QQ音乐 | `com.netease.cloudmusic`, `com.tencent.qqmusic` |

#### 6. 直连节点 IPv4/IPv6 可选

提供三种直连代理模式，可在面板"直接连接"策略组中切换：

- **直连-IPv4优先**：优先走 IPv4，避免 IPv6 不通时的回退延迟
- **直连-IPv6优先**：优先走 IPv6，适合 IPv6 网络环境好的用户
- **直连-双栈**：系统默认行为

#### 7. 其他细节优化

- **NTP 时间同步**：通过 `ntp.aliyun.com` 同步时间，避免系统时钟偏差导致证书校验失败
- **哔哩哔哩 PCDN 屏蔽**：`+.mcdn.bilivideo.com` 指向 0.0.0.0，解决 B 站视频卡顿
- **DoH 服务器 Hosts 映射**：预置阿里/腾讯/Cloudflare/Google DNS 的 IP，避免解析循环

</details>

<details>
<summary>🔍 策略组 (56 个)</summary>

与基础版相同的 56 个策略组，但"直接连接"策略组提供 IPv4优先 / IPv6优先 / 双栈 三种直连节点可选。

</details>

<details>
<summary>📋 规则数 (68 条)</summary>

相比基础版（45 条）增加了 21 条进程级规则和 2 条额外规则：

- 21 条 `PROCESS-NAME` 进程规则（国内高频 App）
- 1 条 `LocationDKS` 域名规则（抖音/快手/小红书）
- 1 条 `GEOIP,CN` IP 规则（中国 IP 兜底直连）

</details>

---

## 🛠️ 使用说明

### 快速开始

1. 选择配置文件（推荐使用 `MihomoTUN-Optimized.yaml`）
2. 修改 `proxy-providers` 中的订阅链接为你的机场地址
3. 修改 `authentication` 和 `secret` 为你自己的密码
4. 导入 Mihomo / Clash Meta 客户端即可

### TUN 模式注意事项

- TUN 模式需要**管理员权限**运行
- **Windows**：建议以管理员身份运行 Mihomo 客户端
- **Linux**：需要 `CAP_NET_ADMIN` 权限或使用 root 运行
- **Android（Nikki 等）**：取消注释 `device: nikki`，并修改 `auto-redirect` 和 `auto-route` 为 `false`
- TUN 模式下 `dns-hijack` 已配置劫持所有 53 端口，防止 DNS 泄漏

### Nikki 用户（Android）

在 TUN 配置中取消注释并修改：

```yaml
tun:
  device: nikki
  auto-route: false
  auto-redirect: false
  auto-detect-interface: false
```

---

## ⚠️ 常见问题

| 问题 | 原因 | 解决方案 |
| :--- | :--- | :--- |
| `loop is detected in ProxyGroup` | 策略组自引用循环 | 使用本配置，已修复此问题 |
| 小红书加载异常 | 走了代理或拿到 fake-ip | 使用优化版，已加 LocationDKS + fake-ip-filter |
| 国内网站速度慢 | DNS 走了国外 | 使用优化版，国内域名已绑定国内 DoH |
| 抖音/B站视频卡顿 | QUIC 被无差别阻断 | 使用优化版，QUIC 阻断已排除国内 IP |
| B站视频缓冲慢 | PCDN 干扰 | 使用优化版，已屏蔽 `mcdn.bilivideo` |

---

## 📐 配置架构图

```
proxy-providers (订阅源)
        │
        ▼
  ┌─────────────┐
  │  地区策略组  │  香港/狮城/日本/韩国/美国/台湾/欧盟
  │  (自动测速   │  每个地区支持：自动测速 + 散列均衡 + 轮询均衡
  │   负载均衡)  │
  └──────┬──────┘
         │
  ┌──────▼──────┐
  │  功能策略组  │  默认代理 / 故障转移 / 国外流量 / 国内流量 / 兜底流量
  └──────┬──────┘
         │
  ┌──────▼──────┐
  │  应用分流    │  YouTube / Netflix / Telegram / AI / 微软 / 谷歌 ...
  └──────┬──────┘
         │
  ┌──────▼──────┐
  │  规则匹配    │  域名规则 + IP规则 + 进程规则 + GeoIP兜底
  └─────────────┘
```

---

## 📝 修改记录

| 版本 | 日期 | 变更 |
| :--- | :--- | :--- |
| v1.0 | 2026-06-14 | 初始版本 MihomoTUN.yaml |
| v1.1 | 2026-06-14 | 新增 MihomoTUN-Optimized.yaml，深度优化国内访问体验 |
| v1.1.1 | 2026-06-14 | 修复 ProxyGroup 自引用循环（SelectFB 替代 SelectPY） |

---

## 🔗 致谢

- 规则集来源：[666OS/rules](https://github.com/666OS/rules)
- 配置风格参考：[HenryChiao/MIHOMO_YAMLS](https://github.com/HenryChiao/MIHOMO_YAMLS)
- Mihomo 核心：[MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo)
- 面板：[Zephyruso/zashboard](https://github.com/Zephyruso/zashboard)
