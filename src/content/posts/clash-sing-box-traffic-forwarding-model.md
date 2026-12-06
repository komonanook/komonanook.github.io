---
author: komo
pubDatetime: 2026-10-19T15:31:13+08:00
modDatetime: 2026-12-06T18:06:00+08:00
draft: false
tags:
  - network
  - proxy
title: 逐跳拆解 Clash 与 sing-box：从 inbound、路由到最终出口
description: 看懂 Clash 与 sing-box 的流量走向：请求从哪个入口进入、规则选中了谁、以及客户端选中的节点是否就是最终出口。
---

## Table of contents

## 为什么要看 inbound / outbound

代理软件的核心工作，可以先简化成三个问题：**流量从哪里进来？软件根据什么决定怎么转发？流量最后从哪里出去？**

在代理软件中，接收流量的入口通常称为 **inbound**。例如，客户端可以在本机监听一个 HTTP 或 SOCKS 代理端口，让应用把请求发送到这个端口；有些软件也能通过 TUN 等方式接收流量。因此，“开启系统代理”通常只会影响遵循系统代理设置的应用，并不代表设备上的所有流量都会进入代理软件。

流量进入软件后，会按照配置的**路由规则**进行匹配。规则可以根据域名、IP、端口等条件，决定流量应交给哪个出口。很多客户端还提供“代理组”，把多个代理节点或策略组织起来，作为规则可以选择的出口。

负责把流量送往目标的出口通常称为 **outbound**。它可以是直连，也可以是一个代理节点或代理组。比如在一个简单的代理场景中，设备上的请求先进入本地代理软件，再由规则选择某个代理节点，最后由该节点把请求转发到目标网站。后面我们就用“经过代理访问目标网站”这个例子，把入口、规则和出口串起来看。

## 代理转发的基本链路

上一节把代理软件看成一个“流量中转站”：流量从入口进来，经过规则判断，再从某个出口发出去。这一节不讲抽象概念，直接跟踪一次访问，看看中间发生了什么。假设浏览器要访问 `https://example.com`，本机运行着 Clash 客户端，规则决定让这次请求走代理节点，链路大致如下：

<figure style="text-align: center;">

![单节点代理转发基本链路](../../assets/images/proxy-forward-link.svg)

<figcaption><em>图 1：一次 HTTPS 请求经代理节点转发到目标网站的链路（按用户本机与远端分区示意）</em></figcaption>

</figure>

### 1. 浏览器把请求交给本地代理

浏览器发起 HTTPS 请求时，需要先建立到目标站点的连接。如果系统代理已开启，而且浏览器遵循系统代理设置，它就会把请求交给本机代理客户端监听的 HTTP 或 SOCKS 端口。

这时，请求的目标仍然是 `example.com:443`。本地代理接收请求，并从中获知目标地址。监听端口只是请求进入客户端的一种方式；如果客户端通过 TUN 等方式接收流量，入口就不是这个本地代理端口。

### 2. Clash 根据规则决定走哪条路

请求进入客户端后，Clash 根据配置中的路由规则进行匹配。比如规则要求 `example.com` 走代理，客户端就会把请求交给相应的代理组。

代理组可以包含多个节点，也可以采用不同策略：由用户手动选择、自动挑选低延迟节点，或在节点故障时切换。最终，代理组会选出一个具体节点作为这次请求的出口。如果规则命中的是 `DIRECT`，请求就会直连目标，不经过代理节点。这里要区分：**规则决定交给哪个出口，代理组负责组织或选择出口。**

### 3. 代理节点把请求转发到目标网站

客户端随后通过选中的代理节点建立连接。以 VLESS 节点为例，本机代理客户端先连接配置的代理服务器，再通过代理协议把目标地址和请求数据交给服务器。

代理服务器收到请求后，代替客户端连接 `example.com:443`。目标网站看到的通常是代理服务器发出的连接，因此对方看到的来源 IP 一般是代理服务器的出口 IP，而不是用户本机的 IP。

这一步里，代理协议负责客户端与代理服务器之间的传输；代理服务器再向目标地址发起连接。**代理节点是流量经过的中间环节，最终访问目标网站的连接由哪一端建立，要看具体代理协议和配置。**

### 4. 响应沿着连接返回

目标网站返回的数据先到代理服务器，再通过已经建立的代理连接返回本机客户端，最后交给浏览器。对浏览器来说，它拿到的是网站的响应；代理软件和代理服务器则负责在中间转发数据。

可以把完整过程压缩成一句话：

> 浏览器发起请求 → 本地客户端接收 → 规则选择出口 → 代理节点连接目标网站 → 响应沿原连接返回。

### 这条链路里，哪些地方容易搞混？

| 容易混淆的点 | 正确的理解 |
| :--- | :--- |
| 开启系统代理 = 所有流量都走代理？ | 否。应用是否遵循系统代理由应用自己决定；对不遵循的应用，需要 TUN、透明代理这类接管整个设备的入口，才能收到它们的流量。 |
| 代理组 = 一台真实服务器？ | 否。它只是一组组织节点的策略（手动选择、自动挑延迟最低、故障时切换），最终要落到一个具体节点上作为出口；如果组里选了 `DIRECT`，流量就直连。 |
| 选中的节点 = 最终出口？ | 不一定。如果配置了链式代理或服务端中转，流量会先经过中转节点、再从另一端落地出去。下一节之后会在「中转家宽案例」里具体展开。 |

> [!NOTE] 排障常见盲区：为什么配了域名规则还是漏走了直连？
> 关键看流量进入 `inbound` 时带的是**域名**还是**已经被解析过的 IP**：
> - 走本地 HTTP / SOCKS 代理端口时，客户端通常直接拿到域名 `example.com`，`DOMAIN-SUFFIX` 规则可直接命中；
> - 走 **TUN 入口**时，代理软件收到的是三层 IP 包。如果本机先通过系统 DNS 解析成了真实 IP，且未开启 **Fake-IP** 或 **域名嗅探（Sniffing）**，规则引擎看到的只有目标 IP，域名规则就匹配不到。

## Clash 和 sing-box 里的对应设计

前面把代理软件的转发过程概括成三个环节：流量从入口进入，路由规则判断走向，最后交给某个出口。Clash 和 sing-box 都能用这套模型来理解，只是配置组织方式不同。

下面用两个简化示例看它们如何表达这条链路（示例仅用于说明概念，地址和端口为占位值，不能直接当作完整配置使用）。

### Clash：规则选择代理组或节点

```yaml
mixed-port: 7890 # [!code highlight]

proxies:
  - name: proxy-1
    type: socks5
    server: 127.0.0.1
    port: 1080

proxy-groups:
  - name: PROXY
    type: select
    proxies:
      - proxy-1
      - DIRECT

rules:
  - DOMAIN-SUFFIX,example.com,PROXY # [!code highlight]
  - MATCH,DIRECT
```

这里，`mixed-port` 是本地 HTTP / SOCKS 入口，供应用把请求交给 Clash。`rules` 按顺序匹配流量：访问 `example.com` 的请求会交给 `PROXY` 代理组；没有命中前面规则的流量，则由 `MATCH` 交给 `DIRECT` 直连。

`PROXY` 是一个代理组，不是具体的代理服务器。这个示例里，它提供 `proxy-1` 和 `DIRECT` 两个选择，用户可以在组内切换实际使用的出口。

### sing-box：路由规则指定 outbound

```json
{
  "inbounds": [
    {
      "type": "mixed",
      "tag": "local-in",
      "listen": "127.0.0.1",
      "listen_port": 7890
    }
  ],
  "outbounds": [
    {
      "type": "socks",
      "tag": "proxy-1",
      "server": "127.0.0.1",
      "server_port": 1080
    },
    {
      "type": "direct",
      "tag": "direct"
    }
  ],
  "route": {
    "rules": [
      {
        "domain_suffix": ["example.com"],
        "action": "route",
        "outbound": "proxy-1"
      }
    ],
    "final": "direct"
  }
}
```

在这个例子里，`inbounds` 定义流量从哪里进入；`outbounds` 定义有哪些出口；`route.rules`（示例采用 sing-box 1.11+ 的 `action: "route"` 动作语法）根据域名匹配请求，并把访问 `example.com` 的流量交给 `proxy-1`。如果没有规则匹配，`final` 指定默认走 `direct`。

### 两者怎么对应？

| 转发环节 | Clash | sing-box |
| :--- | :--- | :--- |
| 接收流量 | `mixed-port` | `inbounds` |
| 匹配流量、决定走向 | `rules` | `route.rules`、`final` |
| 代理出口 | `proxies`，由 `proxy-groups` 组织成代理组供规则选择 | `outbounds`（策略组同样作为 selector/urltest 类 outbound） |

这张表是在**转发模型**上的对照，不代表配置字段能一一互换。比如 Clash 示例里的 `PROXY` 代理组可以提供多个选择，而 sing-box 示例直接由路由规则指定一个 outbound。两边都能表达“匹配流量后选择出口”，只是配置结构和策略组织方式不同。

> 配置示例基于 Clash（Mihomo）与 sing-box 常见配置结构作概念说明。实际字段可能随版本变化，使用前请核对对应版本的官方文档。

## 中转家宽案例：为什么客户端出口 ≠ 最终出口

前面的例子把代理出口简化成了单节点，但实际链路往往不止一跳。客户端选中的节点可能只是**中转节点**，流量从这里还会继续转发，最终经由**家宽出口**连接目标网站。

<figure style="text-align: center;">

![中转家宽两跳链路：本地客户端经路由规则选中中转节点，中转节点再把流量转发到家宽出口，最终连接目标网站](../../assets/images/proxy-relay-homebroadband.svg)

<figcaption><em>图 2：中转家宽链路。中转节点是本地客户端的“出口①”，家宽出口才是“最终出口②”，目标网站看到的来源 IP 是家宽公网 IP</em></figcaption>

</figure>

这里必须把两个“出口”拆开看：
- **本地客户端的出口（出口①）**：路由规则选中并直接连接的下一跳，这里是中转节点；
- **最终出口（出口②）**：实际向目标网站发起 TCP / TLS 连接的一端，这里是家宽出口。

### 两种常见的中转实现形态

从排障和读配置的视角看，两跳中转通常分两种情况：

1. **客户端侧链式代理（配置里直接可见两跳）**  
   由本地客户端自己把两跳串起来——在最终落地的家宽节点上指定“前置中转节点”。以 Clash（Mihomo）和 sing-box 为例，核心只是各自多了一行字段：

   ```yaml
   # Clash (Mihomo)：在落地节点上通过 dialer-proxy 指定前置中转
   proxies:
     - name: relay-node
       type: vless
       server: relay.example.net
       port: 443
       # ...
     - name: home-exit
       type: socks5
       server: home.example.net
       port: 1080
       dialer-proxy: relay-node # [!code highlight]
   ```

   ```json
   // sing-box：在落地 outbound 上通过 detour 指定前置中转
   {
     "outbounds": [
       { "type": "vless", "tag": "relay-node", "server": "relay.example.net", "server_port": 443 },
       {
         "type": "socks",
         "tag": "home-exit",
         "server": "home.example.net",
         "server_port": 1080,
         "detour": "relay-node"
       }
     ]
   }
   ```

   这种模式下，规则指向 `home-exit` 时，客户端会先连上 `relay-node`，再通过它拨号到 `home-exit`，最后由 `home-exit` 访问目标网站。

2. **服务端侧中转（客户端配置里看不出第二跳）**  
   很多专线或中转服务是在中转服务器内部完成下一跳转发的：客户端配置里只能看到一个中转入口节点，甚至连节点名都只写了中转地。此时单看本地配置无法判断最终出口 IP，必须结合实际访问的出口 IP 归属或服务端部署结构来确认。

## 总结

读 Clash 和 sing-box 配置时，别只盯着节点名字或零散字段，顺着流量**逐跳追踪**即可：

1. **入口（inbound）**：流量通过系统代理端口还是 TUN 进入？进来时带的是域名还是 IP？
2. **路由（route / rules）**：命中了哪条规则，落到了直连还是哪个代理组/出口？
3. **逐跳转发（outbound → next hop）**：选中的节点是直接落地，还是通过 `dialer-proxy` / `detour` 或服务端中转继续发往下一跳？
4. **最终出口**：真正向目标网站发起连接的是哪一端？目标站点看到的来源 IP 只取决于这一跳。

## References

- [Mihomo：入站配置](https://wiki.metacubex.one/config/inbound/)
- [Mihomo：路由规则](https://wiki.metacubex.one/config/rules/)
- [Mihomo：代理组配置](https://wiki.metacubex.one/config/proxy-groups/)
- [Mihomo：链式代理（dialer-proxy）](https://wiki.metacubex.one/config/proxies/#dialer-proxy)
- [sing-box：配置文档](https://sing-box.sagernet.org/configuration/)
- [sing-box：Dial Fields（detour）](https://sing-box.sagernet.org/configuration/shared/dial/#detour)
