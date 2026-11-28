---
title: "Clash 使用笔记：配置、规则与常见问题"
date: 2024-01-15T22:20:00+08:00
draft: false
ShowLastMod: false
description: "Clash 的配置文件结构、规则写法、代理组类型、DNS 与 TUN 模式，以及端口冲突、订阅覆盖配置、规则不生效这几个常见问题的排查思路。"
summary: "把 Clash 的配置和规则体系理一遍，顺手记下踩过的几个坑。"
categories: ["工具"]
tags: ["Clash", "网络", "代理", "配置"]
keywords: ["Clash", "mihomo", "代理规则", "TUN", "分流量"]
---

## 为什么值得写下来

我这台机器常年要连各种网络环境：公司内网、家里的 NAS、云上的测试机、还有公开互联网。全都走代理或者全都不走，都不合适——前者卡，后者有些服务加载不出来。

**Clash 解决的核心问题就是「分流」**：按域名、IP、进程、地理位置的规则，决定每一份流量走直连、走代理、还是拒绝。

配置文件看起来吓人，但真正需要理解的只有四块：代理组、规则、DNS、模式。搞明白之后自己改配置就不难了。

## Clash 是什么

一个**规则驱动的代理客户端**。它不是代理服务本身，不提供节点——节点来自你自己的服务器或者订阅。Clash 负责的是：

1. 把本机流量接进来（通过 HTTP/SOCKS 代理，或者 TUN 虚拟网卡）
2. 按你写的规则判断每条连接该走哪条出口
3. 把流量转发给选定的代理节点，或者直接放行

支持 Shadowsocks、VMess、VLESS、Trojan、Hysteria2 等协议，也支持 HTTP/SOCKS5 上游。

> 一个时间点：原版 Clash 核心（Dreamacro/clash）在 2023 年 11 月已经归档停止维护。现在活跃的是 **mihomo**（原 Clash.Meta）核心，配置格式兼容并多了不少特性。新的 GUI 客户端基本都是基于 mihomo 的。

## 配置文件的四个部分

```yaml
# 1) 入口
mixed-port: 7890          # HTTP + SOCKS5 共用一个端口
allow-lan: false          # 是否允许局域网其他设备连进来
bind-address: "*"
mode: rule                # rule / global / direct
log-level: info
external-controller: 127.0.0.1:9090   # 给面板（yacd / metacubexd）用

# 2) 节点
proxies:
  - name: "hk-01"
    type: ss
    server: 1.2.3.4
    port: 8388
    cipher: aes-256-gcm
    password: "xxxx"

# 3) 代理组
proxy-groups:
  - name: PROXY
    type: select
    proxies: ["hk-01", "DIRECT"]

# 4) 规则
rules:
  - DOMAIN-SUFFIX,github.com,PROXY
  - GEOIP,CN,DIRECT
  - MATCH,PROXY
```

四块各管一件事：**入口决定流量怎么进来，节点是出口，代理组决定出口怎么选，规则决定哪条连接用哪个出口。**

## 规则：从上到下，命中即停

规则是整个配置的灵魂。写法统一是 `类型,值,策略`：

```yaml
rules:
  # 域名类
  - DOMAIN,api.example.com,PROXY            # 精确匹配
  - DOMAIN-SUFFIX,google.com,PROXY          # 后缀匹配（含子域名）
  - DOMAIN-KEYWORD,analytics,DIRECT         # 关键词匹配
  - DOMAIN-REGEX,^ads?\..*\.com$,REJECT

  # IP 类
  - IP-CIDR,10.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR6,2001:db8::/32,DIRECT,no-resolve

  # 地域
  - GEOIP,CN,DIRECT

  # 进程（仅 TUN 模式下有效）
  - PROCESS-NAME,Telegram.exe,PROXY

  # 兜底
  - MATCH,PROXY
```

几个必须记住的点：

**顺序决定结果。** 匹配是从上往下，第一条命中就停止，后面不再看。所以 `MATCH` 必须放最后，`GEOIP,CN,DIRECT` 一般放在兜底之前。

**`no-resolve` 很重要。** 加了它的 IP 规则不会为了匹配去解析域名，能少一次 DNS 查询。纯 IP 规则（内网段）通常都该加。

**内网要单独放行。** 不加 `IP-CIDR,192.168.0.0/16,DIRECT` 这类规则，连自家路由器都可能绕一圈。

常见策略有三种：具体节点名、代理组名、以及 `DIRECT`（直连）和 `REJECT`（拒绝，可以当广告拦截用）。

## 代理组：出口怎么选

```yaml
proxy-groups:
  - name: PROXY
    type: select
    proxies: ["auto", "hk-01", "jp-02", DIRECT]

  - name: auto
    type: url-test
    url: "http://www.gstatic.com/generate_204"
    interval: 300
    tolerance: 50
    proxies: ["hk-01", "jp-02", "us-03"]
```

| 类型 | 行为 |
|---|---|
| `select` | 手动选，选完就固定 |
| `url-test` | 定时测延迟，自动选最快的 |
| `fallback` | 按顺序用，当前节点挂了才切下一个 |
| `load-balance` | 按连接/哈希分散到多个节点 |
| `relay` | 串联，流量依次经过多个节点 |

我的习惯是**两层**：底层 `url-test` 自动挑节点，上层 `select` 让手动切换 `auto` / 具体节点 / 直连。这样平时不用管，需要临时指定时也能立刻切。

`tolerance` 是防抖动的——新节点要快出 50ms 才会被切换，避免在两个延迟接近的节点之间反复横跳。

## DNS：最容易被忽略的坑

Clash 里 DNS 配错，会出现「网页打不开但 ping 得通」「代理能用但直连很慢」这类诡异现象。

```yaml
dns:
  enable: true
  ipv6: false
  enhanced-mode: fake-ip          # 关键
  fake-ip-range: 198.18.0.1/16
  fake-ip-filter:
    - "*.lan"
    - "*.local"
    - "stun.*.*"
  nameserver:
    - 223.5.5.5
    - 119.29.29.29
  fallback:
    - https://1.1.1.1/dns-query
    - https://dns.google/dns-query
  fallback-filter:
    geoip: true
    geoip-code: CN
```

**`fake-ip` 是重点。** 开启后，Clash 对域名请求直接返回一个 `198.18.x.x` 的假 IP，不做真实解析——等实际连接建立时，才按规则决定去哪儿、用哪个 DNS 解析。

好处是省掉大量 DNS 往返，坏处是有些程序会因为拿到假 IP 而行为异常（比如某些游戏、某些 uses-IP-直接连接 的客户端）。遇到这类程序，把域名加进 `fake-ip-filter` 就行。

`fallback-filter` 的作用是：`nameserver` 解析出国内 IP 的走国内结果，其余走 `fallback` 的加密 DNS。

## TUN 模式

系统代理只对"走系统代理设置"的程序有效，很多程序不吃这套（命令行工具、部分游戏、Java 应用）。TUN 模式建一块虚拟网卡接管所有流量，就不挑程序了。

```yaml
tun:
  enable: true
  stack: system          # system / gvisor / mixed
  auto-route: true
  auto-detect-interface: true
  dns-hijack:
    - "any:53"
```

开启后需要管理员权限。`stack` 一般用 `system`（基于系统栈，性能好），遇到兼容问题换 `gvisor`。

**TUN + `PROCESS-NAME` 规则配合**才完整：只有接管了全部流量，才能按进程分流。比如让某个下载工具直连、某个聊天软件走代理。

## 几个常见问题

### 端口被占用，起不来

最常见的原因：同时写了 `port`、`socks-port` 和 `mixed-port`，或者和别的程序抢 7890。

排查：

```bash
# Windows
netstat -ano | findstr :7890
# Linux / macOS
lsof -i:7890
```

只留 `mixed-port` 一个入口就够了，它同时提供 HTTP 和 SOCKS5。

### 改了配置但没生效

Clash 只在启动和**收到重载信号**时读配置。改完文件要：

- GUI 客户端里点「重载配置」
- 或者在面板里 reload
- 命令行改完要重启进程

另外 YAML 对缩进敏感，用两个空格，不要用 Tab。语法错了 Clash 通常会报在日志里，`log-level` 调到 `debug` 看得更清楚。

### 订阅一更新，自己的规则就没了

因为订阅会整份覆盖 `config.yaml`。解决办法有三种：

1. **GUI 的 merge / script 功能**：在订阅生成的配置上叠加自己的规则（Clash Verge Rev 支持）
2. **`proxy-providers`**：配置里只写规则，节点从订阅动态拉，两者解耦
3. 用 `rule-providers` 把规则拆成独立文件，订阅更新时只换节点部分

第三种最干净，也是长期维护的推荐做法。

### 规则对了但流量没走对

按这个顺序查：

1. **规则顺序**：是不是前面有条更宽的规则先命中了？
2. **DNS 模式**：`fake-ip` 下如果域名没进 `fake-ip-filter`，可能压根没走到域名规则
3. **连接列表**：在面板的 Connections 里看这条连接实际命中了哪条规则，一目了然
4. **是否是系统代理生效问题**：程序不走系统代理的话，得开 TUN

面板的 Connections 页面是排查分流的**第一现场**，比猜快得多。

### 延迟测试全是超时

`url-test` 用的测试地址可能被节点屏蔽。换成 `http://www.gstatic.com/generate_204` 或 `http://cp.cloudflare.com/generate_204` 试试。

## 一个建议

配置文件别一上来就写几百行规则。

**先只写三条：内网直连、常用域名走代理、`MATCH,PROXY` 兜底。** 跑起来之后，遇到哪个站不对就补一条。这样每条规则你都清楚它为什么存在，配置会一直保持可读。

照抄别人的规则集也能用，但出了问题你不知道该删哪条。

## 最后

代理工具本身是中立的技术，用途取决于怎么用：远程办公访问内网、开发时联调海外服务、排查网络问题，都很正常。

但**使用需遵守所在地的法律法规，以及所在单位的网络管理规定**。本文只记录技术配置方式，不涉及任何服务提供商的推荐，也不保证任何具体用途的合规性。

技术上就记一句话：**规则从上往下匹配、命中即停；DNS 决定用哪个 IP；TUN 决定顺不顺手。**
